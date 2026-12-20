# Train Together: Training Log and Workout Groups

A training log where you can nest entries as deep as you like in a **hierarchical (tree) structure**, plus a board for finding people to work out with.
A 2019 team project with three members (team lead: HyunSu Yoon).

![Training log](docs/training-log.png)

## Why

Workout apps make you pick the exercise, sets and weight in separate fields, which makes logging tedious.
I wanted a log that is as quick to write as a notepad, yet groups entries as year → program → day → exercise → note and lets you fold away the periods you don't need. So we built one.

## Core: hierarchical DB design

A tree of unlimited depth is stored in a single table (`train`). Each row gets its place in the tree from three values.

| Column | Meaning |
|---|---|
| `originNo` | Which top-level entry (tree) the row belongs to |
| `groupOrd` | Order from the top within that tree |
| `groupLayer` | Depth (indent level) |

For example, the top of the screen above is stored like this (`originNo` is the same for all rows).

| Entry | groupOrd | groupLayer |
|---|---|---|
| 2018 | 0 | 0 |
| NSCA block periodization (Jan–Mar) | 1 | 1 |
| 01/01 | 2 | 2 |
| squat 120x5/3 | 3 | 3 |

A single `ORDER BY originNo, groupOrd` returns the tree in display order; you then indent each row by `groupLayer`.

- **Adding a child**: Find where the parent's branch ends (the first row after the parent whose depth is no greater than the parent's). Shift the `groupOrd` of every row after it by 1 and insert the new row there with `groupLayer + 1`.
- **Deleting**: Find the end of the branch the same way and delete the row together with every child in between.
- **Folding and unfolding**: Each row stores its folded state (`collapse`) and visibility (`flag`), so the folded layout stays the same when you come back.

The SQL is in `src/main/java/TrainMapper.xml` (`formula1`–`3`, `deleteFormula*`).

## Workout groups

- Post a group and search by title, content, place or author.
- Join or cancel within the group's size limit; once it is full, no more sign-ups are accepted.
- The place name is turned into coordinates with Google Geocoding and shown on a Leaflet map.

![Group list](docs/party-list.png)

![Group details](docs/party-detail.png)

## Tech

| Part | Used |
|---|---|
| Back end | Java, Spring MVC, MyBatis |
| DB | Oracle |
| Front end | JSP, jQuery, Bootstrap, Leaflet (Mapbox tiles) |
| External API | Google Geocoding |

## Where the code is

| File | Contents |
|---|---|
| `src/main/java/trainproj/spring/springtrain/TrainController.java` | Add, delete, edit and fold log entries |
| `src/main/java/dao/TrainDAO.java` | Steps for computing where to insert or delete |
| `src/main/java/TrainMapper.xml` | SQL that computes tree order |
| `src/main/java/trainproj/spring/springtrain/PartyController.java` | Group posts, search, join and cancel |
| `traintogether.sql` | Oracle tables and sequences |

## Running it

1. Create a `train` account in Oracle and run `traintogether.sql`.
2. Connection settings are in `src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml`.
3. Replace `YOUR_GOOGLE_API_KEY` in the JSPs with your own Google Geocoding API key.
4. Deploy to Tomcat and open `/springtrain`.
