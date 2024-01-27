CREATE USER 'tiktok_db_user'@'%' IDENTIFIED BY 'enter_your_password';
GRANT ALL PRIVILEGES ON tiktok.* TO 'tiktok_db_user'@'%';
FLUSH PRIVILEGES;