create database tiktok; 
use  tiktok;


create table region_info (
	region_code VARCHAR(5) NOT NULL,
    region_name VARCHAR(50) NOT NULL,
    PRIMARY KEY (region_code)
);

CREATE TABLE video_info (
    video_id VARCHAR(50) NOT NULL,
    description TEXT,
    user_name VARCHAR(50) NOT NULL,
    region_code VARCHAR(5) NOT NULL,
    create_time TIMESTAMP,
    music_id VARCHAR(50) DEFAULT NULL,
    duration BIGINT NOT NULL,
    PRIMARY KEY (video_id),
    FOREIGN KEY (region_code) REFERENCES region_info (region_code)
);

CREATE TABLE video_interaction (
    video_id VARCHAR(50) NOT NULL,
    like_count INT DEFAULT 0,
    view_count INT DEFAULT 0,
    share_count INT DEFAULT 0,
    comment_count INT DEFAULT 0,
    PRIMARY KEY (video_id),
    FOREIGN KEY (video_id) REFERENCES video_info (video_id)
);

CREATE TABLE comment_info (
    comment_id BIGINT NOT NULL,
    comment_text TEXT,
    video_id VARCHAR(50) NOT NULL,
    parent_comment_id BIGINT,
    like_count INT DEFAULT 0,
    reply_count INT DEFAULT 0,
    comment_time TIMESTAMP,
    PRIMARY KEY (comment_id),
    FOREIGN KEY (video_id) REFERENCES video_info (video_id),
    FOREIGN KEY (parent_comment_id) REFERENCES comment_info (comment_id)
);

create table hashtag_info (
	hashtag_id BIGINT AUTO_INCREMENT,
    hashtag_name VARCHAR(150) UNIQUE,
    PRIMARY KEY (hashtag_id)
);

create table video_hashtag_map (
	uniq_id BIGINT auto_increment,
	video_id VARCHAR(50) NOT NULL,
	hashtag_id BIGINT NOT NULL,
    PRIMARY KEY (uniq_id),
    FOREIGN KEY (video_id) REFERENCES video_info (video_id),
    FOREIGN KEY (hashtag_id) REFERENCES hashtag_info (hashtag_id)
);

create table auth_info (
	auth_id CHAR(36) DEFAULT (uuid()),
    auth_prefix VARCHAR(25),
    access_key INT UNIQUE,
    primary key(auth_id)
);

create table session_info (
    session_id CHAR(36) DEFAULT (uuid()),
    auth_id CHAR(36) NOT null,
    experiment_condition INT NOT NULL,
    start_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    end_time TIMESTAMP DEFAULT (CURRENT_TIMESTAMP + INTERVAL 30 MINUTE),
    PRIMARY KEY (session_id),
    FOREIGN KEY (auth_id) REFERENCES auth_info (auth_id) ON DELETE CASCADE
);

create table participant_interactions (
    watch_id INT AUTO_INCREMENT,
    session_id CHAR(36) NOT NULL,
    video_id VARCHAR(50) NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    is_liked BOOL,
    PRIMARY KEY (watch_id),
    FOREIGN KEY (video_id) REFERENCES video_info (video_id) ON DELETE CASCADE,
    FOREIGN KEY (session_id) REFERENCES session_info (session_id) ON DELETE CASCADE
);

create table video_url_data (
    video_id VARCHAR(50) NOT NULL,
    video_url TEXT,
    PRIMARY KEY (video_id),
    FOREIGN KEY (video_id) REFERENCES video_info (video_id)
);

CREATE TABLE conversation_info (
    conversation_id CHAR(36) DEFAULT (uuid()) PRIMARY KEY,
    participant1_id CHAR(36),
    participant2_id CHAR(36),
    FOREIGN KEY (participant1_id) REFERENCES auth_info (auth_id) ON DELETE CASCADE,
    FOREIGN KEY (participant2_id) REFERENCES auth_info (auth_id) ON DELETE CASCADE
);

CREATE TABLE messages_info (
    message_id CHAR(36) DEFAULT (uuid()) PRIMARY KEY,
    conversation_id CHAR(36),
    sender_id CHAR(36),
    message_time timestamp,
    content TEXT,
    FOREIGN KEY (sender_id) REFERENCES auth_info (auth_id) ON DELETE CASCADE,
    FOREIGN KEY (conversation_id) REFERENCES conversation_info (conversation_id) ON DELETE CASCADE
);

INSERT INTO region_info (region_code, region_name) VALUES ('US', 'United States');