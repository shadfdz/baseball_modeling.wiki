ETL Process

The majority of the ETL process was performed in MySQL. Since the dataset was time series, the data had to be initially organized in an ascending order. The goal of the ETL process was to create a table of every game with features that contained a difference in historical statistics between the two opposing teams. The table would include columns containing a difference in stats between the opposing starting pitchers, team pitching, and team batting with win or lose as the response column. Since the data was time series, every statistic had to be transformed as a rolling sum or average. For this project, the pitcher counts, team batting, and team pitching were individually joined with the game data. A temporary lookup table was created for each containing rolling average or sums that will be used for calculations in another table. The following is an example for a lookup table of the starting pitcher stats. The rolling averages or sums were performed of each column by partitioning by pitcher over 25 days using a window function [(sql script)](https://github.com/shadfdz/baseball_modeling/blob/master/homework/baseball_stats.sql).

```sql
CREATE TEMPORARY TABLE t_rolling_lookup_starting_pitch ENGINE=MEMORY AS
Select
       local_date,
       g.game_id,
       pitcher,
       SUM(Walk) OVER (PARTITION BY pitcher ORDER BY local_date asc ROWS BETWEEN 25 PRECEDING AND 1 PRECEDING) as r_walk,      
}
```

The values in this tables were further transformed by creating combinations of the rolling sums to create new features. This process was repeated for the team pitching and team batting stat tables. Each of the tables were also join to the game table and rolling sums and average were taken for certain columns that will be further transformed. The same process was performed for the team batting and team pitching data.

```sql
CREATE TEMPORARY TABLE rolling_starting_pitch ENGINE=MEMORY AS
Select rlsp.game_id,
       rlsp.local_date,
       rlsp.pitcher,
       CASE
           WHEN rlsp.r_innings = 0 then 0.0000
           else (rlsp.r_walk + rlsp.r_hit) / rlsp.r_innings
        END as 'SP_WHIP',
       rlsp.r_strikeout/rlsp.r_walk as 'SP_KBB',    
}
```
After creating a three tables of rolling statistics for the starting pitcher, team pitching and team batting, the tables were joined to the team results table which contains data of home team wins. 


```sql
CREATE TABLE baseball_stats ENGINE=MEMORY AS
select tr.local_date, YEAR(tr.local_date) as 'Year', tr.win_lose,
ifnull((rsp.SP_WHIP - rsp2.SP_WHIP), 0) as 'SP_WHIP_d',  
...
join rolling_team_pitch_stats2 rtps2 on tr.game_id = rtps2.game_id and tr.opponent_id = rtps2.team_id
where home_away = 'H'
order by tr.local_date asc;
}
```

The difference for each stats for the opposing teams where performed in the final baseball stats table. The ifnull statement was added to catch any null values. The team results where filtered to home games. 

Initial mistakes to the ETL process was division by zero which resulted to NaNs when loaded to pandas, therefore the case statement was added.
The number of floating zeroes also dictates the precision of the resulting calculation so precision loss was an earlier problem when it was set to 0. A major error in the transformed rolling data was including statistics during game day which resulted to target leakage, therefore the preceding row had to be refernced. With MySQL, the temporary tables had to be duplicated since the temporary tables cannot be reused again. Changing the max heap size is also recommended since the size of the temporary tables can take up memory space.