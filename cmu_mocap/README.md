# CMU Graphics Lab Motion Capture Database (partial)

A partial copy of the [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu),
kept so that [pods](https://github.com/lawrennd/ods) loaders and the teaching
material that uses them keep working when `mocap.cs.cmu.edu` is unreachable.
CMU remains the primary download location in pods; this copy is a fallback.

The files sit under `subjects/<subject>/`, matching CMU's own layout, so
`http://mocap.cs.cmu.edu/subjects/35/35_01.amc` maps to
`subjects/35/35_01.amc` here. They were downloaded from CMU in October 2021
and are unmodified, including their CRLF line endings.

| Subject | Files | pods loader |
|---|---|---|
| 20 | `20.asf`, `20_11.amc` | `cmu_mocap_high_five` |
| 21 | `21.asf`, `21_11.amc` | `cmu_mocap_high_five` |
| 35 | `35.asf`, `35_01.amc`–`35_34.amc` except `35_27.amc` | `cmu_mocap_35_walk_jog` |
| 49 | `49.asf`, `49_18.amc`–`49_20.amc` | `cmu_mocap_49_balance` |

For any other subject, use the original database.

## Licence

From http://mocap.cs.cmu.edu:

> This data is free for use in research projects. You may include this data
> in commercially-sold products, but you may not resell this data directly,
> even in converted form. If you publish results obtained using this data, we
> would appreciate it if you would send the citation to your published paper
> to jkh+mocap@cs.cmu.edu, and also would add this text to your
> acknowledgments section: The data used in this project was obtained from
> mocap.cs.cmu.edu. The database was created with funding from NSF
> EIA-0196217.

## Acknowledgement

The data used in this project was obtained from mocap.cs.cmu.edu.
The database was created with funding from NSF EIA-0196217.
