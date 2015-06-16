# Model情報
## User

| 名称 | カラム名 | 型 | 説明 |
|:----:|:-------:|:--:|:--:|
| 名前 | name | string | |
| メールアドレス | email | string | |
| 性別 | sex | integer | 0:男, 1:女 |
| 誕生日 | birth | date | |
| ロール | role | integer | 0:一般, 100:管理者 |
| その他 | | | deviseで作られるもの |

## Physical

| 名称 | カラム名 | 型 | 制約 | 説明 |
|:----:|:-------:|:--:|:--:|:--:|
| ユーザ | user_id | integer | not null |  |
| 身長 | height | float | not null, default 0 |  |
| 体重 | weight | float | not null, default 0 |  |
| 血圧(高) | sbp | integer | not null, default 0 |  |
| 血圧(低) | dbp | integer | not null, default 0 |  |
| 脈拍数 | pulse | integer | not null, default 0 |  |
| BMI | bmi | float | not null, default 0 |  |
| 測定日 | measurement_date | date | not null |  | 

## Group

| 名称 | カラム名 | 型 | 説明 |
|:----:|:-------:|:--:|:--:|
| グループ名 | name | string | |

## GroupUser

| 名称 | カラム名 | 型 | 説明 |
|:----:|:-------:|:--:|:--:|
| グループ | group_id | integer | |
| ユーザ | user_id | integer | |



