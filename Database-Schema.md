* image

```
+-----------+------------------+------+-----+---------+-------+
| Field     | Type             | Null | Key | Default | Extra |
+-----------+------------------+------+-----+---------+-------+
| place_id  | int(32) unsigned | NO   | MUL | NULL    |       |
| filename  | varchar(48)      | NO   | MUL | NULL    |       |
| timestamp | int(10)          | NO   |     | NULL    |       |
+-----------+------------------+------+-----+---------+-------+
```

* user

```
+---------------+---------------------+------+-----+---------------------+-----------------------------+
| Field         | Type                | Null | Key | Default             | Extra                       |
+---------------+---------------------+------+-----+---------------------+-----------------------------+
| id            | int(32) unsigned    | NO   | PRI | NULL                | auto_increment              |
| name          | varchar(20)         | NO   |     | NULL                |                             |
| email         | varchar(40)         | YES  |     | NULL                |                             |
| phone         | varchar(20)         | NO   | UNI | NULL                |                             |
| passcode      | char(40)            | NO   | MUL | NULL                |                             |
| push_platform | tinyint(1) unsigned | NO   |     | NULL                |                             |
| push_token    | varchar(255)        | NO   |     | NULL                |                             |
| update_time   | timestamp           | NO   |     | CURRENT_TIMESTAMP   | on update CURRENT_TIMESTAMP |
| create_time   | timestamp           | NO   |     | 0000-00-00 00:00:00 |                             |
+---------------+---------------------+------+-----+---------------------+-----------------------------+
```

* place

```
+-------------------+---------------------+------+-----+---------------------+-----------------------------+
| Field             | Type                | Null | Key | Default             | Extra                       |
+-------------------+---------------------+------+-----+---------------------+-----------------------------+
| id                | int(32) unsigned    | NO   | PRI | NULL                | auto_increment              |
| team_name         | varchar(20)         | NO   |     | NULL                |                             |
| team_comment      | varchar(100)        | YES  |     | NULL                |                             |
| country           | varchar(20)         | NO   |     | NULL                |                             |
| city              | varchar(20)         | NO   |     | NULL                |                             |
| location          | varchar(45)         | NO   |     | NULL                |                             |
| address           | varchar(60)         | NO   |     | NULL                |                             |
| price_boy         | tinyint(5) unsigned | NO   |     | NULL                |                             |
| price_girl        | tinyint(5) unsigned | NO   |     | NULL                |                             |
| start_date        | date                | NO   | MUL | NULL                |                             |
| end_date          | date                | NO   |     | NULL                |                             |
| week              | tinyint(2) unsigned | NO   |     | 0                   |                             |
| start_time        | time                | NO   |     | NULL                |                             |
| end_time          | time                | NO   |     | NULL                |                             |
| degree            | tinyint(4) unsigned | NO   |     | 0                   |                             |
| people            | tinyint(2) unsigned | NO   |     | 0                   |                             |
| contact_name      | varchar(20)         | NO   |     | NULL                |                             |
| contact_email     | varchar(45)         | NO   |     | NULL                |                             |
| contact_phone     | varchar(15)         | YES  |     | NULL                |                             |
| device_space      | tinyint(2) unsigned | NO   |     | 0                   |                             |
| device_floor      | tinyint(4) unsigned | NO   |     | 0                   |                             |
| device_ball_brand | tinyint(4) unsigned | NO   |     | 0                   |                             |
| device_ball_price | tinyint(4) unsigned | NO   |     | 0                   |                             |
| device_light      | tinyint(4) unsigned | NO   |     | 0                   |                             |
| device_ac         | tinyint(1) unsigned | NO   |     | 0                   |                             |
| device_water      | tinyint(1) unsigned | NO   |     | 0                   |                             |
| device_bathroom   | tinyint(1) unsigned | NO   |     | 0                   |                             |
| lat               | float(10,6)         | NO   |     | NULL                |                             |
| lon               | float(10,6)         | NO   |     | NULL                |                             |
| update_time       | timestamp           | NO   |     | CURRENT_TIMESTAMP   | on update CURRENT_TIMESTAMP |
| create_time       | timestamp           | NO   |     | 0000-00-00 00:00:00 |                             |
+-------------------+---------------------+------+-----+---------------------+-----------------------------+
```

* sms

```
+-------------+---------------------+------+-----+---------------------+-----------------------------+
| Field       | Type                | Null | Key | Default             | Extra                       |
+-------------+---------------------+------+-----+---------------------+-----------------------------+
| id          | int(32) unsigned    | NO   | PRI | NULL                | auto_increment              |
| phone       | varchar(20)         | NO   | MUL | NULL                |                             |
| code        | char(6)             | NO   | MUL | NULL                |                             |
| type        | tinyint(3) unsigned | NO   |     | NULL                |                             |
| status      | tinyint(1) unsigned | NO   |     | NULL                |                             |
| ip          | int(10) unsigned    | NO   | MUL | NULL                |                             |
| update_time | timestamp           | NO   |     | CURRENT_TIMESTAMP   | on update CURRENT_TIMESTAMP |
| create_time | timestamp           | NO   |     | 0000-00-00 00:00:00 |                             |
| ticket_id   | int(32) unsigned    | YES  |     | NULL                |                             |
+-------------+---------------------+------+-----+---------------------+-----------------------------+
```

* ticket

```
+-------------+---------------------+------+-----+---------------------+-----------------------------+
| Field       | Type                | Null | Key | Default             | Extra                       |
+-------------+---------------------+------+-----+---------------------+-----------------------------+
| id          | int(32) unsigned    | NO   | PRI | NULL                | auto_increment              |
| people      | tinyint(1) unsigned | NO   |     | NULL                |                             |
| date        | date                | NO   |     | NULL                |                             |
| time        | time                | NO   |     | NULL                |                             |
| user_id     | int(32) unsigned    | NO   |     | NULL                |                             |
| place_id    | int(32) unsigned    | NO   | MUL | NULL                |                             |
| status      | tinyint(1) unsigned | NO   |     | NULL                |                             |
| name        | varchar(20)         | NO   |     | NULL                |                             |
| email       | varchar(40)         | NO   |     | NULL                |                             |
| ip          | int(10) unsigned    | NO   |     | NULL                |                             |
| update_time | timestamp           | NO   |     | CURRENT_TIMESTAMP   | on update CURRENT_TIMESTAMP |
| create_time | timestamp           | NO   |     | 0000-00-00 00:00:00 |                             |
+-------------+---------------------+------+-----+---------------------+-----------------------------+
```