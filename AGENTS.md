# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a Python web scraper for NetEase Cloud Music (music.163.com). It scrapes artists, albums, songs, and comments, storing them in a MySQL database.

### Services

| Service | Details |
|---------|---------|
| **MySQL 8.0** | Must run on `localhost:3306`, user `root`, password `1234`, database `test` |
| **Python 3.12** | Runtime with `pymysql`, `requests`, `beautifulsoup4` installed |

### Starting MySQL

```bash
sudo service mysql start
sudo chmod 755 /var/run/mysqld/
```

The socket directory `/var/run/mysqld/` defaults to `drwx------` (mysql-only access). After starting MySQL, run `chmod 755` on it so non-root users can connect via the Unix socket.

### Database Setup

The database `test` must exist with four tables: `artists`, `albums`, `musics`, `comments`. Create them with:

```sql
CREATE DATABASE IF NOT EXISTS test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE test;
CREATE TABLE IF NOT EXISTS artists (ARTIST_ID VARCHAR(20) PRIMARY KEY, ARTIST_NAME VARCHAR(255)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS albums (ALBUM_ID VARCHAR(20) PRIMARY KEY, ARTIST_ID VARCHAR(20)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS musics (MUSIC_ID VARCHAR(20) PRIMARY KEY, MUSIC_NAME VARCHAR(255), ALBUM_ID VARCHAR(20)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS comments (MUSIC_ID VARCHAR(20), COMMENTS INT, DETAILS LONGTEXT) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Running the Scraper Modules

The pipeline runs in order: artists -> albums -> musics -> comments.

```bash
# From the workspace root:
python3 -m music_163.artists
python3 -m music_163.album_by_artist
python3 -m music_163.comments_by_music
```

**Gotcha:** `music_by_album.py` uses `import sql` instead of `from music_163 import sql`, so it must be run from inside `music_163/`:

```bash
cd music_163 && python3 music_by_album.py
```

### Lint

```bash
flake8 --max-line-length=200 music_163/
```

Existing warnings are only about long cookie header strings (E501) — these are in the original code and should not be "fixed."

### Notes

- The scraper targets live NetEase Music pages. The HTML structure may have changed since the project was written, so `artists.py` may not find CSS selectors. The encrypted comments API (`comments_by_music.py`) still returns valid JSON.
- The `proxies` field in `comments_by_music.py` (port 10800) is only used when `flag=True` and is optional.
