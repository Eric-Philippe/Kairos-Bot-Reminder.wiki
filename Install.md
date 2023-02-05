Just install the latest release, and change those two files with your config' parameters !

### .env

```env
TOKEN_KAIROS="YOUR_TOKEN_GOES_HERE"
CRONTAB_KEY="YOUR_CRONTAB_KEY_GOES_HERE"
DEV="true"
``` 

### mysql.json

The file has to be located in the config folder in the src folder

```json
mysql.json
{
  "SQL_Option": {
    "host": "HOST_IP",
    "port": "HOST_PORT",
    "user": "USERNAME_OF_THE_DB",
    "password": "PASSWORD_OF_THE_DB",
    "database": "DB_TO_WORK_WITH"
  }
}
```