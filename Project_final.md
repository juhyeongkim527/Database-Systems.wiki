# 1. ER diagram / Relational diagram

위 변경사항을 적용한 ER diagram과 Relational diagram은 아래와 같습니다.

## ER diagram

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6a69060a-e580-46c4-8bda-11e3bcb42d07/image.png)

## Relational diagram

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/667d4cc3-ba0e-40f3-8822-aa74dfb933b6/image.png)

## DBeaver 엔티티 관계도(참고)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/beef47af-d6a8-4900-81e4-f738a89ef969/image.png)

# 2. 실행 스크린샷 + 소스 코드 / SQL 문

## 0. 데이터베이스, 테이블 생성 `CREATE` SQL 문

제출한 `music_streaming_service.sql` 파일 내에, 기존 데이터베이스와 테이블이 있다면 초기화하고 새로운 데이터베이스와 테이블을 생성하는 `DROP`, `CREATE` SQL 문을 포함하여 제출하였습니다.

모든 Table에 대한 SQL문을 작성하면, 너무 불필요하게 보고서의 페이지가 길어질 수 있고, 

제출한`music_streaming_service.sql` 파일 내에 SQL 문이 전부 첨부되어 있기 때문에 `music_streaming_service` database를 생성하고 `music` table을 생성하는 SQL문만 아래에서 설명하고 넘어가도록 하겠습니다.

```sql
drop database if exists music_streaming_service;
create database if not exists music_streaming_service;
use music_streaming_service;

...
...

drop table if exists music;
create table if not exists music (
    `id` int auto_increment not null,
    `adm_id` int not null,
    `name` varchar(50) not null,
    `album` varchar(50) default null,
    `genre` varchar(20) not null,
    `lyrics_file_path` text default null,
    `duration` time not null,
    `cover_img_path` text default null,
    `file_path` text not null,
    `release_date` date not null,
    `play_count` int default 0,
    `register_date` date not null,
    `like_count` int default 0,
    primary key (`id`),
    unique (`name`),
    constraint `music_ibfk_1` foreign key (`adm_id`) references `admin` (`id`) on delete cascade
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

먼저 `music_streaming_service`라는 이름의 database가 존재한다면, 초기화를 위해 `drop`해준 후 `create` 해주었습니다.

그리고 해당 database에 table을 추가하기 위해서 `use` 를 해주었습니다.

`music` table의 경우도 이미 같은 이름의 table이 존재하면 `drop`해서 초기화해주고, 설계한 스키마에 따라 table을 `create`해주었습니다.

Primary Key를 `id`로 사용하였고, 음악 제목인 `name`이 겹치지 않도록 Candidate Key로 등록해주었습니다.

그리고 `constraint`를 등록하여 `adm_id`가 앞에서 이미 생성한 `admin` table의 `id` Attribute를 가리키도록 하였습니다.

그럼 이제 프로그램을 구성하는 각 메뉴의 실행 스크린샷과 함께, 이를 구현한 소스 코드와 SQL문에 대해 차례대로 설명하도록 하겠습니다.

```python
import pymysql as pms
import os
import datetime
import threading
import time
import queue

# Connect to the database
db = pms.connect(
    host='localhost',
    port=3306,
    user='root',
    password=os.environ['MYSQL_PASSWORD'],
    db='music_streaming_service',
    charset='utf8mb4',
)

cursor = db.cursor()
```

먼저 MYSQL 로컬호스트에 연결하기 위해 `pymysql` 을 통해 `connect`를 해주었고, `cursor`를 통해 데이터베이스에 접근할 수 있도록 해주었습니다.

소스 코드와 SQL문에 대한 설명에서는, 어떤 함수가 사용되었는지, 함수에서 중요한 코드가 무엇인지, 내부에서 사용된 SQL문이 무엇이 있는지에 대해 설명하는 방식으로 진행해보도록 하겠습니다.

## 1. 로그인 메뉴

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/8ae1b47e-3370-4893-8121-9889b60c9a72/image.png)

가장 먼저 시작 화면에 나오는 로그인 메뉴는 위와 같고, `login_menu` 함수에서 구현됩니다.

각 메뉴의 기능에 대한 스크린샷을 아래에 이어가도록 하겠습니다

### 1-1. 사용자 회원가입

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/c839fa4e-2c59-4993-9144-121043b12654/image.png)

사용자 회원가입 기능은 위 스크린샷과 같고, `sign_up_user` 함수에서 구현됩니다. 

아래와 같이 각 입력에 대하여 최대 길이를 넘어가거나 형식과 알맞지 않은 입력의 경우 재입력을 받도록 하였습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/e88fec54-ac01-48b6-9a4d-1962cced5585/image.png)

중복 아이디 검사의 경우, 아래의 SQL문을 통해 `user` 테이블에서 `uid`에 해당하는 tuple을 `SELECT`로 조회하여, 

만약 tuple이 존재할 경우 이미 해당 `uid`를 가지는 사용자 계정이 존재하는 것이기 때문에 재입력을 받도록 하였습니다.

```sql
sql = "SELECT * FROM user WHERE uid = %s"
cursor.execute(sql, (uid))
result = cursor.fetchall()
```

로그인에 성공할 경우 아래의 SQL문을 통해, 입력 받은 각 Attribute의 값을 `user` 테이블에 `INSERT` 해주도록 하였습니다.

```python
sql = "INSERT INTO user (uid, upw, name, email, sign_up_date, birth_date, gender) VALUES (%s, %s, %s, %s, %s, %s, %s)"
cursor.execute(sql, (uid, upw, name, email, sign_up_date, birth_date, gender))
cursor.connection.commit()
```

뒤에서도 확인가능하지만, DBeaver를 통해서도 `user` 테이블에 아래와 같이 입력한 tuple이 잘 추가된 것을 확인할 수 있습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/5918f63a-9035-4b80-99bf-2e5f4610a282/image.png)

### 1-2. 관리자 회원가입

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/be106284-daa5-4a20-a370-3fbde76f71ed/image.png)

사용자 회원가입과 거의 동일한 과정을 통해 `sign_up_admin` 함수를 통해 구현되었습니다.

여기서 입력 받는 관리자 역할은 `admin_role` 테이블에 저장되고, 뒤에서 볼 관리자 페이지에서의 역할을 나타내게 됩니다.

회원가입 성공시 아래와 같은 SQL문을 통해 `admin` 테이블과 `admin_role` 테이블에 tuple을 추가하게 됩니다.

```python
sql = "INSERT INTO admin (aid, apw, name, email) VALUES (%s, %s, %s, %s)"
cursor.execute(sql, (aid, apw, name, email))

adm_id = cursor.lastrowid  # Insert한 admin의 id를 가져오기

sql = "INSERT INTO admin_role (adm_id, adm_role) VALUES (%s, %s)"
for role in adm_roles:
    if (role == 'M'):
        cursor.execute(sql, (adm_id, admin_roles_list[0]))
    elif (role == 'U'):
        cursor.execute(sql, (adm_id, admin_roles_list[1]))
    elif (role == 'S'):
        cursor.execute(sql, (adm_id, admin_roles_list[2]))

cursor.connection.commit()
```

### 1-3. 사용자 로그인

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/60151be9-27c9-4834-b5b8-50dca7fea1eb/image.png)

`sign_in_user` 함수에서 구현되고, 아래의 SQL문을 통해 `user` 테이블에서 입력한 `uid`와 `upw`값을 만족하는 tuple이 존재할 경우 로그인에 성공하도록 하였습니다.

```python
sql = "SELECT * FROM user WHERE uid = %s AND upw = %s"
cursor.execute(sql, (uid, upw))
result = cursor.fetchall()
```

만약 위 SQL문에 따라 tuple이 존재하지 않을 경우 아래와 같이 로그인 실패가 뜨고, 다시 로그인 메뉴로 돌아가게 됩니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/d502378e-d8a7-4122-b485-6ba012753ea1/image.png)

### 1-4. 관리자 로그인

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6ce9c925-8d7f-4e8d-92fc-5560afcc3471/image.png)

`sign_in_admin` 함수로 구현되고, 사용자 로그인과 완전히 같은 방식으로 로그인이 구현됩니다.

사용된 SQL문은 아래와 같고, 바로 위에서 설명한 것과 완전히 동일하게 `admin` 테이블에서 `SELECT`를 통해 tuple이 존재하는지 검사하여 로그인 성공 여부를 판단합니다.

```python

sql = "SELECT * FROM admin WHERE aid = %s AND apw = %s"
cursor.execute(sql, (aid, apw))
result = cursor.fetchall()
```

## 2. 관리자 메뉴

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/32a5deec-2547-473d-906e-ff6b1ad99815/image.png)

방금 바로 위에서 회원가입한 관리자 계정으로 접근하면, 위와 같이 관리자의 이름과 역할을 가져와서 보여주고, 여러 메뉴들을 보여줍니다.

로그인 성공시 `sign_in_admin` 함수에서 `SELECT`를 통해 얻은 tuple의 `id`를 `admin_menu(id)` 함수에 전달하여 호출해주고, 해당 값을 통해 아래의 SQL문에서 관리자 이름을 가져옵니다.

그리고, `admin_role` 테이블에서도 Foreign Key인 `adm_id`과 같은 tuple을 가져와서 해당 tuple을 순회하며 `adm_id = id`인 tuple의 `role`을 출력해줍니다.

```python
sql = 'SELECT * FROM admin WHERE id = %s'
cursor.execute(sql, (id))
result = cursor.fetchall()
print(f"안녕하세요, {result[0][3]}님 !")
sql = 'SELECT * FROM admin_role WHERE adm_id = %s'
cursor.execute(sql, (id))
result = cursor.fetchall()
for (i, role) in enumerate(result):
    if (role[1] == 'music_manager'):
        print(f"역할{i+1} : 음악 관리자")
    elif (role[1] == 'user_manager'):
        print(f"역할{i+1} : 사용자 관리자")
    elif (role[1] == 'system_manager'):
        print(f"역할{i+1} : 시스템 관리자")
```

### 2-1. 음악 관리

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/ade80200-2969-4bdc-be7f-219308125f73/image.png)

관리자 메뉴에서 음악 관리를 누르면, 아래와 같이 음악 관리 메뉴로 들어가게 됩니다. 해당 함수는 `manage_music(id)` 함수로 구현되어있습니다. 

관리자의 역할이 음악 관리자가 아닌 경우 해당 관리 메뉴에 들어갈 수 없게 되고, 사용자 관리, 시스템 관리 기능도 동일합니다.

### 음악 등록

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/7185c3b3-a5e0-4a64-8fec-de5668c7fc32/image.png)

음악 등록은 `register_music(id)` 함수를 통해 구현되고, 스크린샷은 위와 같습니다.

사용자에게 각 attribute에 대한 값을 입력 받아서 아래와 같이 `music`과 `music_artist` 테이블에 tuple을 추가합니다.

```python
sql = "INSERT INTO music (adm_id, name, album, genre, lyrics_file_path, duration, cover_img_path, file_path, release_date, register_date) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s)"
cursor.execute(sql, (adm_id, title, album, genre, lyrics_file_path, duration,
               cover_img_path, file_path, release_date, register_date))
cursor.connection.commit()

mus_id = cursor.lastrowid

sql = "INSERT INTO music_artist (mus_id, mus_artist) VALUES (%s, %s)"
for artist_ in artist_list:
    cursor.execute(sql, (mus_id, artist_))

cursor.connection.commit()
```

### 음악 목록 보기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/4c892c90-6b3c-430c-9484-2e76f74f980c/image.png)

위와 같이 **3. 음악 목록 보기** 메뉴를 누르면, 로그인한 `admin` 계정이 방금 등록한 음악을 확인할 수 있습니다.

`list_music(id)` 함수에 해당 내용이 구현되어있고, 아래의 SQL문을 통해 `music` 테이블에서 로그인한 관리자 계정의 `id` 값과 `adm_id` 값이 같은(=해당 관리자가 등록한) tuple만을 가져와서 정보를 보여줍니다.

```python
sql = "SELECT * FROM music WHERE adm_id = %s"
cursor.execute(sql, (id))
result = cursor.fetchall()
```

그리고 artist의 정보를 가져와서 출력할 때는 아래와 같이 `music_artist` 테이블에서 가져오도록 하였습니다.

```python
sql = "SELECT * FROM music_artist WHERE mus_id = %s"
cursor.execute(sql, (music[0]))
artist = cursor.fetchall()
for artist_ in artist:
    print(f"아티스트 : {artist_[1]}")
```

### 음악 삭제

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/bd2e8018-1df7-4a08-a1d2-e0d619153a47/image.png)

위와 같이 방금 등록한 음악을 삭제할 수 있습니다. Maniac이라는 음악을 등록했다가 방금 삭제했기 때문에 음악 목록 보기에서 등록한 음악이 없다고 뜨게 됩니다.

이는 `delete_music(id)` 함수에서 구현하였고, 아래의 SQL문으로 입력한 `name`의 음악이 존재하는지 확인한 후, 존재한다면 해당 tuple의 `id`를 가져와서 `DELETE`를 통해 삭제하도록 하였습니다.

```python
sql = "SELECT * FROM music WHERE name = %s"
cursor.execute(sql, (title))
result = cursor.fetchall()

...

mus_id = result[0][0]
sql = "DELETE FROM music WHERE id = %s"
cursor.execute(sql, (mus_id))
cursor.connection.commit()
```

참고로, 해당 관리자가 등록하지 않은 음악도 삭제해도 되는 것일까라는 정책에 대해 고민하였는데, 일단 음악 관리자라면 모든 음악을 삭제할 수 있는 권한이 있는 사람이라고 생각하여 아래와 같이 꼭 등록하지 않은 음악인지 체크하는 SQL문으로는 사용하지 않도록 하였습니다.

```python
sql = "SELECT * FROM music WHERE name = %s and adm_id = %s"
cursor.execute(sql, (title, id))
```

### 2-2. 사용자 관리

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/20c48598-517b-4810-b30c-d71d73b228b6/image.png)

위와 같이 사용자 관리 메뉴의 경우 `manage_user` 함수에서 구현하도록 하였습니다.

### 사용자 검색

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/be2e58c6-fa8e-42c0-9614-e1bed32de2e7/image.png)

`search_user` 함수에서 찾고자 하는 사용자의 이름을 입력한 경우, 사용자의 정보가 나오도록 구현하였습니다.

아래의 SQL문과 같이 `LIKE`를 사용하여, `user` 테이블에서 입력 받은 사용자의 이름이 포함되어 있는 `tuple`을 전부 리턴하도록 하였습니다.

```python
sql = "SELECT * FROM user WHERE name LIKE %s"
cursor.execute(sql, ('%' + name + '%'))
result = cursor.fetchall()
```

### 사용자 삭제

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/956419f6-97ae-4953-8370-1b07bd625071/image.png)

위에서 검색한 사용자의 id를 통해 사용자 계정 자체를 삭제하는 기능을 `delete_user` 함수에서 구현하였습니다.

해당 기능을 사용하면, 뒤에서 볼 사용자과 관련된 여러 table의 tuple이 전부 삭제됩니다.

예를 들어, `CREATE` 시에 아래의 SQL문을 통해 `on delete cascade`가 되어 있기 때문에 사용자가 삭제되면 관련된 `like_music`의 tuple도 삭제되게 됩니다.

```python
drop table if exists like_music;
create table if not exists like_music (
    `usr_id` int not null,
    `mus_id` int not null,
    `like_date` date not null,
    primary key (`usr_id`, `mus_id`),
    constraint `like_music_ibfk_1` foreign key (`usr_id`) references `user` (`id`) on delete cascade,
    constraint `like_music_ibfk_2` foreign key (`mus_id`) references `music` (`id`) on delete cascade
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

그리고 아래의 SQL문을 통해 입력 받은 사용자의 `id`에 해당하는 tuple이 `user` 테이블에 존재하는지 `SELECT`로 확인한 후, 존재한다면 `DELETE`로 삭제하게 됩니다.

```python
sql = "SELECT * FROM user WHERE id = %s"
cursor.execute(sql, (id))
result = cursor.fetchall()

...

sql = "DELETE FROM user WHERE id = %s"
cursor.execute(sql, (id))
cursor.connection.commit()
```

삭제하고 동일하게 다시 사용자를 검색하면 아래와 같이 존재하지 않게 됩니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6c3170f2-d340-44c0-b9a5-07d6b3094966/image.png)

### 2-2. 시스템 관리

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/78c857a3-1d15-43a6-b712-ed1fb4f1fd90/image.png)

위와 같이 `manage_system` 함수를 통해 시스템 관리 메뉴를 구현하였습니다.

### 모든 관리자 보기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/4fc82160-fe35-4329-9b99-0366f10c77ed/image.png)

`list_all_admins` 함수에서 현재 데이터베이스에 존재하는 모든 관리자의 목록을 출력하도록 하였습니다.

아래의 SQL문을 통해 조건없이 `admin` 테이블의 모든 관리자 계정에 해당하는 tuple을 가져오고, 각 tuple에 대하여 `id`를 통해 다시 `admin_role`에서 역할을 가져와서 출력해줍니다.

```python
sql = "SELECT * FROM admin"
cursor.execute(sql)
result = cursor.fetchall()

...

sql = "SELECT adm_role FROM admin_role WHERE adm_id = %s"
cursor.execute(sql, (admin[0]))
role = cursor.fetchall()
```

### 관리자 역할 변경

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/4a4f5959-55a7-46e4-b8db-672079e66ff2/image.png)

`change_role_of_admin` 함수를 통해, 시스템 관리자는 각 관리자들의 역할을 변경할 수 있도록 하였습니다.

먼저, `id = 1`인 관리자의 역할을 삭제하고 다시 추가하는 과정을 아래에서 진행해보도록 하겠습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/fc88454d-1de8-4ce2-ac97-975d83029666/image.png)

`delete_role` 함수를 통해 위처럼 관리자의 역할을 삭제할 수 있습니다.

먼저, 해당 관리자의 역할을 `SELECT`로 전부 가져와서 출력해주고, 출력과 동시에 소스 코드에서 `role_list` 배열에 추가해줍니다.

 입력 받은 역할이 `role_list`에 존재하는지 확인하여 해당 관리자가 그 역할을 가지고 있다면 `admin_role` 테이블에서 해당 `role`을 가지는 `adm_id`의 tuple을 삭제해줍니다.

```python
sql = "SELECT adm_role FROM admin_role WHERE adm_id = %s"
cursor.execute(sql, (adm_id))
result = cursor.fetchall()

...

if (role not in role_list):
    print("존재하지 않는 역할입니다. 다시 입력하세요.")

...

sql = "DELETE FROM admin_role WHERE adm_id = %s AND adm_role = %s"
cursor.execute(sql, (adm_id, role))
cursor.connection.commit()
```

그 후에 다시 아래와 같이 역할을 추가하기 위해 동일한 관리자 `id`를 살펴보면, **사용자 관리자** 역할이 삭제된 것을 확인할 수 있고, 다시 `add_role` 함수를 통해 역할을 추가할 수 있습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/48b49fe3-6d7e-4827-9852-3d6ff5b3f788/image.png)

해당 함수에서는 위와 동일하게 `role_list` 배열을 통해 이미 존재하는 역할인지 확인한 후, 아래와 같은 `INSERT` SQL문을 통해 `admin_role` 테이블에, 입력한 `adm_id` 와 `role`을 가지는 새로운 tuple을 추가하게 됩니다.

```python
if (role in role_list):
    print("이미 존재하는 역할입니다. 다른 역할을 입력하세요.")
    change_role_of_admin(id)
else:
    sql = "INSERT INTO admin_role (adm_id, adm_role) VALUES (%s, %s)"
    cursor.execute(sql, (adm_id, role))
    cursor.connection.commit()
```

### 로그아웃, 계정 삭제

로그아웃을 하면 다시 `login_menu` 함수를 호출하여 로그인 메뉴로 돌아가고, 계정 삭제시 사용자 계정을 삭제한 것과 동일한 방식으로 자신이 로그인한 계정을 삭제합니다.

```python
sql = "DELETE FROM admin WHERE id = %s"
cursor.execute(sql, (id))
cursor.connection.commit()
print("계정이 삭제되었습니다.")
```

## 3. 사용자 메뉴

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/7b785f5d-2f5a-43d1-bad7-49ae4fcf73d1/image.png)

사용자 메뉴는 `user_menu` 함수로 구현되어있고, 각 입력에 따라 위에 보이는 기능을 호출하게 됩니다.

### 음악 검색

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/fc309f65-b2b1-48e3-a8cb-444cbe156812/image.png)

`search_music` 함수를 통해 구현되고, 앞에서도 사용했듯이 `SELECT`에 `LIKE`를 추가한 아래의 SQL문을 통해 입력 받은 음악의 제목이 포함된 tuple을 `music` 테이블에서 찾습니다.

```python
sql = "SELECT * FROM music WHERE name LIKE %s"
cursor.execute(sql, ('%' + title + '%'))
result = cursor.fetchall()
```

그리고, 아티스트의 정보는 아래의 SQL을 통해 `music_artist` 테이블에서 가져오게 됩니다.

```python
sql = "SELECT * FROM music_artist WHERE mus_id = %s"
cursor.execute(sql, (music[0]))
artist = cursor.fetchall()
```

### 아티스트 검색

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/b9d14411-230f-4d31-907d-1772b968f6e1/image.png)

아티스트 검색의 경우 `search_artist` 함수에서 구현되고, 위의 `search_music`과 동일하게 `SELECT`에 `LIKE`를 추가하여 아래와 같이 SQL문으로 아티스트를 가져옵니다.

```python
sql = "SELECT * FROM music_artist WHERE mus_artist LIKE %s"
cursor.execute(sql, ('%' + artist + '%'))
result = cursor.fetchall()
```

그리고, 가져온 아티스트의 tuple에서 0번째 Attribute인 `mus_id`를 가져와서 아래의 SQL문을 통해 `music` 테이블에서 해당 아티스트의 음악을 가져와서 제목을 출력해줍니다.

```python
sql = "SELECT * FROM music WHERE id = %s"
cursor.execute(sql, (artist[0]))
music = cursor.fetchall()
```

### 사용자 검색

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/7ffeecef-56d6-4354-95b2-653cd61c352b/image.png)

뒤에서 플레이리스트를 공유하고 싶은 사용자를 찾기 위해 사용자 검색 메뉴를 추가하였습니다.

앞에서 구현한 `search_user` 함수에서 인자로 `from_admin` 을 전달해주지 않으면 수행 후 `admin_menu` 함수로 이동하지 않기 때문에 그대로 사용할 수 있습니다.

SQL문은 위에서 이미 설명했기 때문에 생략하도록 하겠습니다.

### Top 10

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/080eb260-d1ab-4edf-9295-908b0d52db78/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/e5e2164d-7580-440a-98d2-e297220eeda6/image.png)

`show_top_10_music(id, table)` 함수를 통해 `play_count`, `like_count` 에 따른 내림차순으로 음악을 출력해주는 기능을 구현하였습니다.

`table` 인자에 전달해준 값에 따라 `play_count`, `like_count` 를 전달했는지에 따라 다른 출력을 나타내게 됩니다.

아래의 SQL문을 통해, `table` 으로 입력 받은 Attribute의 값을 내림차순(`ORDER BY ~ DESC`)으로 10개(`LIMIT 10`) tuple을 찾아오도록 하였습니다.

```python
sql = f"SELECT * FROM music ORDER BY {table} DESC LIMIT 10"
cursor.execute(sql)
result = cursor.fetchall()
```

그리고, 각 tuple에 대해 아래의 반복문을 통해 출력을 해주게 됩니다.

```python
for i, music in enumerate(result):
      print(f"<Top {i + 1} Music>")
      print(f"음악 id : {music[0]}")
      print(f"제목 : {music[2]}")
      if (table == 'play_count'):
          print(f"재생 횟수 : {music[10]}")
      elif (table == 'like_count'):
          print(f"좋아요 수 : {music[12]}")
      print()
```

### 음악 듣기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/afaa0c2a-a59c-402f-88f4-b545bebad75b/image.png)

`play_music` 함수를 통해 음악 재생 메뉴를 구현하였습니다. 입력에 따라 음악을 일시정지, 다시 재생, 종료, 좋아요, 싫어요 기능을 사용할 수 있습니다.

그리고, 음악을 전부 듣고 난 이후에는 아래와 같이 `user_music_log` 테이블에 재생 시간과, 재생 날짜가 저장됩니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/0528e239-897f-47c3-b628-a0e7c2b8518d/image.png)

이후에 이를 분석에 이용할 수 있을 것이라고 생각합니다.

해당 기능의 SQL문은 아래와 같습니다.

```python
sql = "INSERT INTO user_music_log (mus_id, usr_id, play_duration, play_date_time) VALUES (%s, %s, %s, %s)"
cursor.execute(sql, (mus_id, id, playing_timedelta, datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
cursor.connection.commit()
```

만약 여기서 좋아요 또는 싫어요를 누르면, `like_music` 또는 `dislike_music` 테이블에 사용자와 음악의 정보가 tuple로 저장됩니다.

만약 이미 음악에 좋아요가 눌러져있다면, `like_music`의 tuple을 삭제하고 `music` 테이블의 `like_count`를 1 감소시킵니다.

싫어요의 경우 완전히 반대로 실행됩니다.

해당 SQL문은 아래와 같습니다.

```python
if (is_like):
    sql = "select * from like_music where usr_id = %s and mus_id = %s"
    cursor.execute(sql, (id, mus_id))
    result = cursor.fetchall()

    if (len(result) == 0):
        sql = "INSERT INTO like_music (usr_id, mus_id, like_date) VALUES (%s, %s, %s)"
        cursor.execute(sql, (id, mus_id, datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
        cursor.connection.commit()

        sql = "UPDATE music SET like_count = like_count + 1 WHERE id = %s"
        cursor.execute(sql, (mus_id))
        cursor.connection.commit()

        sql = "SELECT * FROM dislike_music WHERE usr_id = %s and mus_id = %s"
        cursor.execute(sql, (id, mus_id))
        result = cursor.fetchall()
        if (len(result) != 0):
            sql = "DELETE FROM dislike_music WHERE usr_id = %s and mus_id = %s"
            cursor.execute(sql, (id, mus_id))
            cursor.connection.commit()
```

싫어요 기능은 완전히 반대로 동일하기 때문에 좋아요 기능만 설명하면, 먼저 이미 좋아요가 눌러져있는지 `select`로 확인합니다.

만약 좋아요가 눌러져있지 않다면, `like_music`에 tuple을 추가하고 `UPDATE`로 `like_count`를 1 증가시켜줍니다.

그리고, 만약 해당 음악이 싫어요가 눌러져있다면 `dislike_music`에 `select`를 통해 확인하여 해당 tupe을 삭제해줍니다.

그리고 참고로, 구현할 때 플레이 시간이 계속 초마다 바뀌면서 출력되는데 동시에 입력을 받기 위해 별도 `threading`을 통해 `display_playing_time` 함수를 구현하고, `play_music_input` 함수를 통해서 `queue`에 입력을 추가하여 입출력을 처리하였습니다.

### 내 플레이리스트

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/38d0b47f-ad73-4292-8b88-d43b2a62af17/image.png)

`my_playlist` 함수를 통해 나의 플레이리스트 메뉴가 구성되고, 위 메뉴 중 하나를 선택하여 기능을 이용할 수 있습니다.

### 1. 나의 플레이리스트 목록 보기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/dc4b41c6-bd0a-4bc3-ac59-dd37f28be3f8/image.png)

위와 같이 `show_my_playlist`로 구현된 플레이리스트 목록 보기 기능을 확인할 수 있습니다.

```python
sql = "SELECT * FROM play_list WHERE create_usr_id = %s"
cursor.execute(sql, (id))
result = cursor.fetchall()

...

sql = "SELECT * FROM play_list_music WHERE pl_id = %s"
cursor.execute(sql, (play_list[0]))
result_ = cursor.fetchall()

...
sql = "SELECT * FROM music WHERE id = %s"
                cursor.execute(sql, (music[1]))
                result__ = cursor.fetchall()
```

위 SQL문을 통해, 먼저 내가 만든 `play_list`와 그 안에 속한 음악을 가져오기 위해 `play_list_music`에 접근합니다.

그리고 공유한 플레이리스트에 접근하기 위해 `play_list_share` 에 접근하여 해당 tuple에 저장된 `pl_id`를 읽어와서 다시 `play_list`에 접근하여 위와 동일하게 `play_list_music`에 접근하여 음악을 가져옵니다.

```python
sql = "SELECT * FROM play_list_share WHERE usr_id = %s"
cursor.execute(sql, (id))
result = cursor.fetchall()
```

위와 동일한 부분은 생략하였습니다.

### 2. 플레이리스트 생성

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/e6714a60-10ed-4058-9536-1af2bfc3a771/image.png)

위와 같이 `make_playlist` 함수에서 플레이리스트를 생성할 수 있습니다.

여기서 플레이리스트의 조회 권한과, 공유 권한을 설정할 수 있는데 이 부분은 나중에 플레이리스트를 공유하는 부분에서 자세히 설명하도록 하겠습니다.

SQL문은 아래와 같고, `play_list` 테이블에 새로운 tuple을 추가하게 됩니다.

```python
sql = "INSERT INTO play_list (create_usr_id, name, create_date, view_access, share_access) VALUES (%s, %s, %s, %s, %s)"
cursor.execute(sql, (id, name, create_date, view_access, share_access))
cursor.connection.commit()
```

### 3. 플레이리스트 권한 수정

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/31892513-f017-48f9-8b2c-8b191b698db3/image.png)

`edit_access_of_playlist`함수를 통해 플레이리스트의 권한을 수정할 수 있습니다. 권한을 수정할 플레이리스트의 이름을 입력하면, 차례대로 `play_list`와 `play_list_share` 을 확인하며 내가 생성한 플레이리스트인지 공유받은 플레이리스트인지 확인합니다.

`play_list` 에서 `id`를 찾으면 권한을 입력 받아 변경합니다. 해당 SQL문은 아래와 같습니다.

먼저, `SELECT`로 `play_list`에서 `id`와 `create_usr_id`가 자신인 플레이리스트를 가져옵니다.

왜냐하면 다른 유저의 플레이리스트의 권한을 바꿀 수는 없기 때문에 `create_usr_id`가 꼭 필요합니다.

만약 tuple을 찾은 경우 `UPDATE`를 통해 입력 받은 권한으로 tuple을 변경합니다.

```python
sql = "SELECT * FROM play_list WHERE id = %s and create_usr_id = %s"
cursor.execute(sql, (play_list_id, id))
result = cursor.fetchall()

...

sql = "UPDATE play_list SET view_access = %s, share_access = %s WHERE id = %s"
cursor.execute(sql, (view_access, share_access, play_list_id))
cursor.connection.commit()
```

그리고 `play_list`테이블에서 `id`에 해당하는 tuple이 존재하면, 다시 `play_list_share` 테이블에서 탐색합니다. SQL문은 아래와 같습니다. 여기서도 당연히 위와 같은 이유로 `usr_id`가 꼭 필요합니다.

```python
sql = "SELECT * FROM play_list_share WHERE usr_id = %s and pl_id = %s"
cursor.execute(sql, (id, play_list_id))
result = cursor.fetchall()

...

sql = "UPDATE play_list_share SET view_access = %s WHERE usr_id = %s and pl_id = %s"
cursor.execute(sql, (view_access, id, play_list_id))
cursor.connection.commit()
```

여기서도 tuple을 찾지 못하면 나의 플레이리스트가 아니므로, 플레이리스트가 없다는 출력과 함께 메뉴로 돌아갑니다.

참고로, 뒤에서 보겠지만 공유 받은 플레이리스트를 공유할 때는 원본 플레이리스트를 공유하도록 설정하였기 때문에 공유 권한인 `share_access` 가 따로 존재하지 않습니다.

### 4. 플레이리스트에 음악 추가

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/bb9dedad-1cdc-47a8-9548-4a85e537cb31/image.png)

`add_music_to_playlist` 함수에서 플레이리스트에 음악을 추가할 수 있습니다. 음악을 추가할 플레이리스트를 입력 받은 후 내가 생성한 플레이리스트일 경우에만 음악을 추가할 수 있도록 하였습니다.

왜냐하면 다른 음악 스트리밍 서비스(유튜브뮤직, 스포티파이)등의 경우도 내가 생성한 플레이리스트에만 음악을 추가할 수 있도록 되어있고, 데이터의 중복을 피하기 위해서 이것이 더 효율적이라고 생각했습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/de7b2eaa-c056-44d7-b4e5-31e489b5d5fe/image.png)

위와 같이 공유된 플레이리스트에 음악을 추가하려고 하면 할 수 없다는 메시지와 함께 메뉴로 돌아갑니다.

그럼 이제 음악 추가 과정을 아래에서 SQL문으로 살펴보겠습니다.

```python
sql = "SELECT * FROM play_list WHERE id = %s and create_usr_id = %s"
cursor.execute(sql, (play_list_id, id))
result = cursor.fetchall()
```

해당 SQL문을 통해 `play_list` 테이블에서 먼저 찾아주고, 만약 여기 존재하지 않고 `play_list_share` 테이블에 존재하면 공유된 플레이리스트에는 음악을 추가할 수 없다는 출력을 해줍니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/9383d825-9ba0-4ca2-bd4e-6e6947b1a2dc/image.png)

```python
sql = "SELECT * FROM music WHERE name = %s"
cursor.execute(sql, (title))
result = cursor.fetchall()

if (len(result) == 0):
    print(f"\"{title}\" 제목의 음악이 존재하지 않습니다. 다시 입력하세요.")
    my_playlist(id)
else:
    mus_id = result[0][0]

    sql = "SELECT * FROM play_list_music WHERE mus_id = %s and pl_id = %s"
    cursor.execute(sql, (mus_id, play_list_id))
    result = cursor.fetchall()

if (len(result) != 0):
    print("이미 플레이리스트에 추가된 음악입니다.")
else:
    sql = "INSERT INTO play_list_music (mus_id, pl_id, register_date) VALUES (%s, %s, %s)"
    cursor.execute(sql, (mus_id, play_list_id, datetime.datetime.now().strftime("%Y-%m-%d")))
    cursor.connection.commit()
```

그리고 위와 같이 입력 받은 음악이 존재하는지 `SELECT`로 확인하고, 다시 `play_list_music`에서 이미 내가 해당 플레이리스트에 음악을 등록했는지 `SELECT`로 다시 확인하고, `INSERT`로 마지막에 음악을 등록해줍니다.

### 5. 플레이리스트에서 음악 삭제

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/fe93d968-b599-4c28-a15d-4b32ef7e4854/image.png)

`delete_music_from_playlist` 함수를 통해 플레이리스트에서 음악을 삭제할 수 있습니다. 

플레이리스트에 음악을 추가하는 것과 거의 동일한 논리로 구현되어있습니다. 

공유된 플레이리스트가 아닌 내 플레이리스트에만 음악을 삭제할 수 있기 때문에 이를 `SELECT`로 확인하는 부분은 위와 동일하므로 생략하겠습니다.

그리고 음악이 존재하는지, 플레이리스트에 해당 음악이 존재하는지 `SELECT`로 확인하는 부분도 위와 동일하므로 생략하겠습니다.

만약 삭제 조건이 되면, 아래와 같이 `DELETE`를 통해 `play_list_music`에서 해당 tuple을 삭제합니다.

```python
sql = "DELETE FROM play_list_music WHERE mus_id = %s and pl_id = %s"
cursor.execute(sql, (mus_id, play_list_id))
cursor.connection.commit()
```

### 6. 플레이리스트 삭제

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/5b5f6475-0845-49d4-8ac5-41d9fa8c72a5/image.png)

`delete_playlist`함수를 통해 플레이리스트를 삭제하는 기능을 구현하였습니다.

`play_list` 테이블은 `play_list_music`과 `play_list_share`가 Foreign Key로 참조하고, on delete cascade이기 때문에 `play_list` 의 tuple이 삭제되면, 해당 `id`를 가리키는 `play_list_music`과 `play_list_share` tuple도 함께 삭제됩니다.

아래 SQL문을 보면, 먼저 `play_list` 테이블에 접근하여 입력 받은 `id`의 플레이리스트가 내 플레이리스트인지 찾고 찾았다면 삭제할 것이고, 내 플레이리스트에 없다면 `play_list_share`테이블에 접근하여 공유받은 플레이리스트를 삭제할 것입니다.

참고로 당연히 공유받은 플레이리스트는 `play_list_share` tuple만 삭제되고 원본 `play_list`는 삭제되지 않습니다.

```python

sql = "SELECT * FROM play_list WHERE id = %s and create_usr_id = %s"
cursor.execute(sql, (play_list_id, id))
result = cursor.fetchall()

if (len(result) != 0):
    sql = "DELETE FROM play_list WHERE id = %s"
    cursor.execute(sql, (play_list_id))
    cursor.connection.commit()
    print("플레이리스트 삭제 성공 !")
    my_playlist(id)

else:
    sql = "SELECT * FROM play_list_share WHERE usr_id = %s and pl_id = %s"
    cursor.execute(sql, (id, play_list_id))
    result = cursor.fetchall()

    if (len(result) != 0):
        sql = "DELETE FROM play_list_share WHERE usr_id = %s and pl_id = %s"
        cursor.execute(sql, (id, play_list_id))
        cursor.connection.commit()
```

### 다른 사용자의 플레이리스트 공유하기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6fd8e318-6e3c-4ffb-9862-eb76ab05848c/image.png)

`share_playlist`함수를 통해 다른 사용자의 플레이리스트를 공유할 수 있는 기능을 추가하였습니다.

먼저 플레이리스트를 공유하고 싶은 사용자의 `id` 를 입력하면 해당 사용자의 플레이리스트 목록을 보여준 후, 공유할 플레이리스트의 `id`를 입력하면 해당 플레이리스트를 공유하게 됩니다.

여기서 만약 공유 권한이 거부된 플레이리스트를 공유하려고 하면 아래와 같이 공유할 수 없도록 하였습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/b61de51e-d350-4016-a21c-a4184f42bb6a/image.png)

플레이리스트를 공유한 후 다시 내 플레이리스트의 목록을 보면 아래와 같이 공유가 잘 된 것을 확인할 수 있습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/1d002bca-6db0-40f3-ac3c-57884f3e0260/image.png)

어떤 SQL문이 사용되었는지 하나씩 살펴보도록 하겠습니다.

```python
sql = 'SELECT * FROM user WHERE id = %s'
cursor.execute(sql, (usr_id))
result = cursor.fetchall()
```

먼저 플레이리스트를 확인할 사용자의 `id` 를 입력 받습니다.

```python
sql = 'SELECT * FROM play_list WHERE create_usr_id = %s'
cursor.execute(sql, (usr_id))
result = cursor.fetchall()
```

그리고 해당 사용자의 플레이리스트를 가져옵니다.

```python
for play_list in result:
    if (play_list[4] == 'A'):  # view_access
```

플레이리스트를 출력할 때, `play_list`의 `view_access`가 A인 경우에만 플레이리스트를 출력하도록 하였습니다.

사용자가 공유한 플레이리스트도 위와 같은 방식으로 가져오므로 생략하겠습니다.

```python
sql = "SELECT * FROM play_list WHERE id = %s"
cursor.execute(sql, (play_list_id))
result = cursor.fetchall()
```

그리고 이제 공유할 플레이리스트의 `id`를 입력 받은 후, 가져온 `play_list`의 `create_usr_id`가 자신이거나, `share_access`가 D인 경우 오류를 출력하고 메뉴로 돌아갑니다.

```python
if (result[0][1] == id):
    print("내가 생성한 플레이리스트입니다. 메뉴로 돌아갑니다.")
    print()
    user_menu(id)
if (result[0][5] == 'D'):
    print("해당 플레이리스트는 공유가 거부된 상태입니다. 메뉴로 돌아갑니다.")
    print()
    user_menu(id)
```

공유할 자격을 만족한 경우, 아래와 같이 `play_list_share`에서 이미 공유받은 플레이리스트인지 확인하고, 아닌 경우 `INSERT`를 통해 `play_list_share`에 플레이리스트를 추가합니다. 참고로 처음에 `view_access`는 A로 설정되도록 하였고, 만약 이를 바꾸고 싶으면 위에서 본 권한 변경 메뉴를 사용하면 됩니다.

```python
sql = "SELECT * FROM play_list_share WHERE usr_id = %s and pl_id = %s"
cursor.execute(sql, (id, play_list_id))
result = cursor.fetchall()

if (len(result) != 0):
    print("이미 공유한 플레이리스트입니다. 메뉴로 돌아갑니다.")
    print()
    user_menu(id)
else:
    sql = "INSERT INTO play_list_share (usr_id, pl_id, share_date, view_access) VALUES (%s, %s, %s, %s)"
    cursor.execute(sql, (id, play_list_id, datetime.datetime.now().strftime("%Y-%m-%d"), 'A'))
    cursor.connection.commit()
```

### 좋아요 누른 음악 보기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/0f2d9ead-a55c-458d-9267-e1e12a73718e/image.png)

`show_liked_music`에서 좋아요를 누른 음악의 리스트를 볼 수 있는 기능을 구현하였습니다.

사용된 SQL문은, 먼저 `like_music` 테이블에서 로그인한 user의 `id`와 `usr_id`가 같은 tuple을 가져옵니다.

```python
sql = "SELECT * FROM like_music WHERE usr_id = %s"
cursor.execute(sql, (id))
result = cursor.fetchall()
```

그리고 해당 튜플의 `mus_id` attribute를 가져와서 아래의 SQL문을 통해 음악의 제목을 가져와서 출력해줍니다.

```python
sql = "SELECT * FROM music WHERE id = %s"
cursor.execute(sql, (music[1]))
result_ = cursor.fetchall()
```

### 사용자 정보 수정

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/7cc9af56-d9ee-4886-9c0d-88a69ba79e91/image.png)

사용자 수정 메뉴는 위와 같고, `edit_user_info` 함수에서 구현되어있습니다.

먼저 해당 사용자의 정보를 출력해준 후, 입력 값에 따라 변경할 Attribute를 지정하여 `UPDATE`로 변경해줍니다.

예를 들어 아이디를 변경하면 아래와 같은 SQL문을 사용합니다.

```python
sql = "UPDATE user SET uid = %s WHERE id = %s"
cursor.execute(sql, (uid, id))
cursor.connection.commit()
```

나머지의 경우 전부 `SET` 뒤의 attribute만 바뀌므로 설명은 생략하도록 하겠습니다.

### 계정삭제

계정 삭제의 경우도 관리자 계정 삭제와 완전히 과정이 동일하므로 중복된 설명은 생략하도록 하겠습니다.

그럼 여기까지 보고서를 마치도록 하겠습니다. 읽어주셔서 감사합니다.