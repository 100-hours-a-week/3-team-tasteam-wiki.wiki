```sql

CREATE TABLE "member" (
	"id"	BIGINT		NOT NULL,
	"nickname"	VARCHAR(50)		NOT NULL,
	"email"	VARCHAR(255)		NOT NULL,
	"status"	VARCHAR(20)		NOT NULL,
	"role"	VARCHAR(20)		NOT NULL,
	"profile_image_url"	VARCHAR(500)		NULL,
	"last_login_at"	TIMESTAMP		NULL,
	"agreed_terms_at"	TIMESTAMP		NULL,
	"agreed_privacy_at"	TIMESTAMP		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_MEMBER" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "member"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "member"."status" IS 'ENUM(''ACTIVE'', ''BLOCKED'', ''WITHDRAWN'')';
COMMENT ON COLUMN "member"."role" IS 'ENUM(''USER'', ''ADMIN'')';

CREATE TABLE "member_oauth_account" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"provider"	VARCHAR(20)		NOT NULL,
	"provider_user_id"	VARCHAR(100)		NOT NULL,
	"provider_user_email"	VARCHAR(255)		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_MEMBER_OAUTH_ACCOUNT" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_member_oauth_account_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "member_oauth_account"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "member_oauth_account"."provider" IS 'ENUM(''KAKAO'', ''GOOGLE'')';

CREATE TABLE "group" (
	"id"	BIGINT		NOT NULL,
	"name"	VARCHAR(100)		NOT NULL,
	"type"	VARCHAR(20)		NOT NULL,
	"logo_image_url"	VARCHAR(500)		NULL,
	"address"	VARCHAR(255)		NOT NULL,
	"detail_address"	VARCHAR(255)		NULL,
	"location"	geometry(Point, 4326)		NULL,
	"join_type"	VARCHAR(20)		NOT NULL,
	"email_domain"	VARCHAR(100)		NULL,
	"status"	VARCHAR(20)	DEFAULT 'ACTIVE'	NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_GROUP" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "group"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "group"."type" IS 'ENUM(''OFFICIAL'', ''UNOFFICIAL'')';
COMMENT ON COLUMN "group"."location" IS '4326 (WGS84) + PostGIS';
COMMENT ON COLUMN "group"."join_type" IS 'ENUM(''EMAIL'', ''PASSWORD'')';
COMMENT ON COLUMN "group"."status" IS 'ENUM(''ACTIVE'', ''INACTIVE'')';

CREATE TABLE "group_auth_code" (
	"id"	BIGINT		NOT NULL,
	"group_id"	BIGINT		NOT NULL,
	"code"	VARCHAR(20)		NOT NULL,
	"expires_at"	TIMESTAMP		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_GROUP_AUTH_CODE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_group_TO_group_auth_code_1" FOREIGN KEY ("group_id") REFERENCES "group" ("id")
);

COMMENT ON COLUMN "group_auth_code"."id" IS 'SEQUENCE';

CREATE TABLE "subgroup" (
	"id"	BIGINT		NOT NULL,
	"group_id"	BIGINT		NOT NULL,
	"name"	VARCHAR(100)		NOT NULL,
	"description"	VARCHAR(500)		NULL,
	"profile_image_url"	VARCHAR(500)		NULL,
	"join_type"	VARCHAR(20)		NOT NULL,
	"join_password"	VARCHAR(255)		NULL,
	"status"	VARCHAR(20)	DEFAULT 'ACTIVE'	NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_SUBGROUP" PRIMARY KEY ("id"),
	CONSTRAINT "FK_group_TO_subgroup_1" FOREIGN KEY ("group_id") REFERENCES "group" ("id")
);

COMMENT ON COLUMN "subgroup"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "subgroup"."join_type" IS 'ENUM(''OPEN'', ''PASSWORD'')';
COMMENT ON COLUMN "subgroup"."status" IS 'ENUM(''ACTIVE'', ''INACTIVE'')';

CREATE TABLE "subgroup_member" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"subgroup_id"	BIGINT		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_SUBGROUP_MEMBER" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_subgroup_member_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id"),
	CONSTRAINT "FK_subgroup_TO_subgroup_member_1" FOREIGN KEY ("subgroup_id") REFERENCES "subgroup" ("id")
);

COMMENT ON COLUMN "subgroup_member"."id" IS 'SEQUENCE';

CREATE TABLE "group_member" (
	"id"	BIGINT		NOT NULL,
	"group_id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_GROUP_MEMBER" PRIMARY KEY ("id"),
	CONSTRAINT "FK_group_TO_group_member_1" FOREIGN KEY ("group_id") REFERENCES "group" ("id"),
	CONSTRAINT "FK_member_TO_group_member_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "group_member"."id" IS 'SEQUENCE';

CREATE TABLE "group_request" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"status"	VARCHAR(20)		NOT NULL,
	"email"	VARCHAR(255)		NOT NULL,
	"request_type"	VARCHAR(20)		NOT NULL,
	"company_name"	VARCHAR(30)		NOT NULL,
	"address"	VARCHAR(255)		NOT NULL,
	"detail_address"	VARCHAR(255)		NULL,
	"postal_code"	VARCHAR(16)		NULL,
	"agreed_terms_at"	TIMESTAMP		NULL,
	"agreed_privacy_at"	TIMESTAMP		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"request_result_group_id"	BIGINT		NULL,
	CONSTRAINT "PK_GROUP_REQUEST" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_group_request_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "group_request"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "group_request"."status" IS 'ENUM(''PENDING'', ''APPROVED'', ''REJECTED'')';
COMMENT ON COLUMN "group_request"."request_type" IS 'ENUM(''OFFICIAL'', ''UNOFFICIAL'')';

CREATE TABLE "refresh_token_blacklist" (
	"id"	BIGINT		NOT NULL,
	"user_id"	BIGINT		NULL,
	"refresh_token"	VARCHAR(255)		NOT NULL,
	"expires_at"	TIMESTAMP		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_REFRESH_TOKEN_BLACKLIST" PRIMARY KEY ("id"),
	CONSTRAINT "UQ_REFRESH_TOKEN_BLACKLIST_TOKEN" UNIQUE ("refresh_token")
);

COMMENT ON COLUMN "refresh_token_blacklist"."id" IS 'SEQUENCE';

CREATE INDEX "IDX_REFRESH_TOKEN_BLACKLIST_EXPIRES_AT" ON "refresh_token_blacklist" ("expires_at");

CREATE TABLE "notification" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"notification_type"	VARCHAR(20)		NOT NULL,
	"title"	VARCHAR(120)		NOT NULL,
	"body"	VARCHAR(500)		NOT NULL,
	"deep_link"	VARCHAR(500)		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"read_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_NOTIFICATION" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_notification_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "notification"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "notification"."notification_type" IS 'ENUM(''CHAT'', ''SYSTEM'', ''NOTICE'')';
COMMENT ON COLUMN "notification"."deep_link" IS '페이지 이동용 링크';

CREATE TABLE "member_notification_preference" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"channel"	VARCHAR(20)		NOT NULL,
	"notification_type"	VARCHAR(20)		NOT NULL,
	"is_enabled"	BOOLEAN		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_MEMBER_NOTIFICATION_PREFERENCE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_member_notification_preference_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "member_notification_preference"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "member_notification_preference"."channel" IS 'ENUM(''PUSH'', ''EMAIL'', ''SMS'', ''WEB'')';
COMMENT ON COLUMN "member_notification_preference"."notification_type" IS 'ENUM(''CHAT'', ''SYSTEM'', ''NOTICE'')';

CREATE TABLE "push_notification_target" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"fcm_token"	VARCHAR(255)		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_PUSH_NOTIFICATION_TARGET" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_push_notification_target_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "push_notification_target"."id" IS 'SEQUENCE';

CREATE TABLE "image" (
	"id"	BIGINT		NOT NULL,
	"file_name"	VARCHAR(255)		NOT NULL,
	"file_size"	BIGINT		NOT NULL,
	"file_type"	VARCHAR(100)		NOT NULL,
	"storage_key"	VARCHAR(500)		NOT NULL,
	"status"	VARCHAR(20)	DEFAULT 'PENDING'	NOT NULL,
	"created_at"	TIMESTAMP	DEFAULT CURRENT_TIMESTAMP	NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_IMAGE" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "image"."file_size" IS '파일 크기 (bytes)';
COMMENT ON COLUMN "image"."file_type" IS 'MIME Type';
COMMENT ON COLUMN "image"."storage_key" IS 'S3 Object Key (실제 저장 경로)';
COMMENT ON COLUMN "image"."status" IS 'ENUM(''PENDING'', ''ACTIVE'', ''DELETED'')';

CREATE TABLE "keyword" (
	"id"	BIGINT		NOT NULL,
	"name"	VARCHAR(50)		NOT NULL,
	"type"	VARCHAR(20)		NOT NULL,
	CONSTRAINT "PK_KEYWORD" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "keyword"."type" IS 'ENUM(''VISIT_PURPOSE'', ''COMPANION_TYPE'', ''WAITING_EXPERIENCE'', ''POSITIVE_ASPECT'')';

CREATE TABLE "restaurant" (
	"id"	BIGINT		NOT NULL,
	"name"	VARCHAR(100)		NOT NULL,
	"address"	VARCHAR(255)		NOT NULL,
	"location"	geometry(Point, 4326)		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_RESTAURANT" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "restaurant"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "restaurant"."address" IS '파생속성';
COMMENT ON COLUMN "restaurant"."location" IS '4326 (WGS84) + PostGIS';

CREATE TABLE "restaurant_address" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"sido"	varchar(20)		NULL,
	"sigungu"	varchar(30)		NULL,
	"eupmyeondong"	varchar(30)		NULL,
	"postal_code"	varchar(16)		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_RESTAURANT_ADDRESS" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_restaurant_address_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "restaurant_address"."id" IS 'SEQUENCE';

CREATE TABLE "food_category" (
	"id"	BIGINT		NOT NULL,
	"name"	VARCHAR(20)		NOT NULL,
	CONSTRAINT "PK_FOOD_CATEGORY" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "food_category"."id" IS 'SEQUENCE';

CREATE TABLE "restaurant_food_category" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"food_category_id"	BIGINT		NOT NULL,
	CONSTRAINT "PK_RESTAURANT_FOOD_CATEGORY" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_restaurant_food_category_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id"),
	CONSTRAINT "FK_food_category_TO_restaurant_food_category_1" FOREIGN KEY ("food_category_id") REFERENCES "food_category" ("id")
);

COMMENT ON COLUMN "restaurant_food_category"."id" IS 'SEQUENCE';

CREATE TABLE "restaurant_image" (
	"id"	BIGINT		NOT NULL,
	"image_id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"sort_order"	INT	DEFAULT 0	NOT NULL,
	"created_at"	TIMESTAMP	DEFAULT CURRENT_TIMESTAMP	NOT NULL,
	CONSTRAINT "PK_RESTAURANT_IMAGE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_image_TO_restaurant_image_1" FOREIGN KEY ("image_id") REFERENCES "image" ("id"),
	CONSTRAINT "FK_restaurant_TO_restaurant_image_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "restaurant_image"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "restaurant_image"."sort_order" IS '이미지 정렬 순서';

CREATE TABLE "menu_categories" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"name"	VARCHAR(100)		NOT NULL,
	"display_order"	INT		NOT NULL	DEFAULT 0,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL	DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT "CK_MENU_CATEGORIES_DISPLAY_ORDER" CHECK ("display_order" >= 0),
	CONSTRAINT "PK_MENU_CATEGORIES" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_menu_categories_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "menu_categories"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "menu_categories"."name" IS '카테고리명 (메인, 음료 등)';
COMMENT ON COLUMN "menu_categories"."display_order" IS '노출 순서';

CREATE INDEX "IDX_MENU_CATEGORIES_RESTAURANT_DISPLAY_ORDER" ON "menu_categories" ("restaurant_id", "display_order");

CREATE TABLE "menus" (
	"id"	BIGINT		NOT NULL,
	"category_id"	BIGINT		NOT NULL,
	"name"	VARCHAR(150)		NOT NULL,
	"description"	VARCHAR(500)		NULL,
	"price"	INT		NOT NULL,
	"image_url"	VARCHAR(500)		NULL,
	"is_recommended"	BOOLEAN		NOT NULL	DEFAULT FALSE,
	"display_order"	INT		NOT NULL	DEFAULT 0,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL	DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT "CK_MENUS_PRICE" CHECK ("price" >= 0),
	CONSTRAINT "CK_MENUS_DISPLAY_ORDER" CHECK ("display_order" >= 0),
	CONSTRAINT "PK_MENUS" PRIMARY KEY ("id"),
	CONSTRAINT "FK_menu_categories_TO_menus_1" FOREIGN KEY ("category_id") REFERENCES "menu_categories" ("id")
);

COMMENT ON COLUMN "menus"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "menus"."name" IS '메뉴명';
COMMENT ON COLUMN "menus"."description" IS '메뉴 설명';
COMMENT ON COLUMN "menus"."price" IS '표시 가격 (원 단위)';
COMMENT ON COLUMN "menus"."image_url" IS '메뉴 이미지 URL';
COMMENT ON COLUMN "menus"."is_recommended" IS '추천 메뉴 여부';
COMMENT ON COLUMN "menus"."display_order" IS '노출 순서';

CREATE INDEX "IDX_MENUS_CATEGORY_DISPLAY_ORDER" ON "menus" ("category_id", "display_order");

CREATE TABLE "restaurant_schedule_overrides" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"date"	DATE		NOT NULL,
	"open_time"	TIME		NULL,
	"close_time"	TIME		NULL,
	"is_closed"	BOOLEAN		NOT NULL,
	"reason"	VARCHAR(255)		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "CK_RESTAURANT_SCHEDULE_OVERRIDES_TIME" CHECK (
		("is_closed" = TRUE AND "open_time" IS NULL AND "close_time" IS NULL)
		OR
		("is_closed" = FALSE AND "open_time" IS NOT NULL AND "close_time" IS NOT NULL AND "open_time" < "close_time")
	),
	CONSTRAINT "PK_RESTAURANT_SCHEDULE_OVERRIDES" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_restaurant_schedule_overrides_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "restaurant_schedule_overrides"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "restaurant_schedule_overrides"."is_closed" IS '휴무 여부';
COMMENT ON COLUMN "restaurant_schedule_overrides"."reason" IS '휴무 사유';

CREATE UNIQUE INDEX "UQ_RESTAURANT_SCHEDULE_OVERRIDES_RESTAURANT_DATE" ON "restaurant_schedule_overrides" ("restaurant_id", "date");

CREATE TABLE "restaurant_weekly_schedules" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"day_of_week"	SMALLINT		NOT NULL,
	"open_time"	TIME		NULL,
	"close_time"	TIME		NULL,
	"is_closed"	BOOLEAN		NOT NULL,
	"effective_from"	DATE		NULL,
	"effective_to"	DATE		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "CK_RESTAURANT_WEEKLY_SCHEDULES_DAY_OF_WEEK" CHECK ("day_of_week" BETWEEN 1 AND 7),
	CONSTRAINT "CK_RESTAURANT_WEEKLY_SCHEDULES_TIME" CHECK (
		("is_closed" = TRUE AND "open_time" IS NULL AND "close_time" IS NULL)
		OR
		("is_closed" = FALSE AND "open_time" IS NOT NULL AND "close_time" IS NOT NULL AND "open_time" < "close_time")
	),
	CONSTRAINT "CK_RESTAURANT_WEEKLY_SCHEDULES_EFFECTIVE_RANGE" CHECK (
		"effective_from" IS NULL OR "effective_to" IS NULL OR "effective_from" <= "effective_to"
	),
	CONSTRAINT "PK_RESTAURANT_WEEKLY_SCHEDULES" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_restaurant_weekly_schedules_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "restaurant_weekly_schedules"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "restaurant_weekly_schedules"."day_of_week" IS '요일 (1=월 ~ 7=일)';
COMMENT ON COLUMN "restaurant_weekly_schedules"."is_closed" IS '휴무 여부';
COMMENT ON COLUMN "restaurant_weekly_schedules"."effective_from" IS '정책 종료 시점';

CREATE INDEX "IDX_RESTAURANT_WEEKLY_SCHEDULES_RESTAURANT_DOW_EFFECTIVE" ON "restaurant_weekly_schedules" ("restaurant_id", "day_of_week", "effective_from", "effective_to");

CREATE TABLE "ai_restaurant_feature" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"content"	VARCHAR(1000)		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_AI_RESTAURANT_FEATURE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_ai_restaurant_feature_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "ai_restaurant_feature"."id" IS 'SEQUENCE';

CREATE TABLE "ai_restaurant_recommendation" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"reason"	VARCHAR(1000)		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_AI_RESTAURANT_RECOMMENDATION" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_ai_restaurant_recommendation_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "ai_restaurant_recommendation"."id" IS 'SEQUENCE';

CREATE TABLE "ai_restaurant_review_analysis" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"summary"	VARCHAR(1000)		NOT NULL,
	"positive_review_ratio"	DECIMAL(3,2)		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_AI_RESTAURANT_REVIEW_ANALYSIS" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_ai_restaurant_review_analysis_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "ai_restaurant_review_analysis"."id" IS 'SEQUENCE';

CREATE TABLE "review" (
	"id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"group_id"	BIGINT		NOT NULL,
	"subgroup_id"	BIGINT		NULL,
	"content"	VARCHAR(1000)		NULL,
	"is_recommended"	BOOLEAN		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_REVIEW" PRIMARY KEY ("id"),
	CONSTRAINT "FK_restaurant_TO_review_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id"),
	CONSTRAINT "FK_member_TO_review_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id"),
	CONSTRAINT "FK_group_TO_review_1" FOREIGN KEY ("group_id") REFERENCES "group" ("id"),
	CONSTRAINT "FK_subgroup_TO_review_1" FOREIGN KEY ("subgroup_id") REFERENCES "subgroup" ("id")
);

COMMENT ON COLUMN "review"."id" IS 'SEQUENCE';

CREATE TABLE "review_keyword" (
	"id"	BIGINT		NOT NULL,
	"review_id"	BIGINT		NOT NULL,
	"keyword_id"	BIGINT		NOT NULL,
	CONSTRAINT "PK_REVIEW_KEYWORD" PRIMARY KEY ("id"),
	CONSTRAINT "FK_review_TO_review_keyword_1" FOREIGN KEY ("review_id") REFERENCES "review" ("id"),
	CONSTRAINT "FK_keyword_TO_review_keyword_1" FOREIGN KEY ("keyword_id") REFERENCES "keyword" ("id")
);

COMMENT ON COLUMN "review_keyword"."id" IS 'SEQUENCE';

CREATE TABLE "review_image" (
	"id"	BIGINT		NOT NULL,
	"image_id"	BIGINT		NOT NULL,
	"review_id"	BIGINT		NOT NULL,
	"domain_id"	BIGINT		NOT NULL,
	"sort_order"	INT	DEFAULT 0	NOT NULL,
	"created_at"	TIMESTAMP	DEFAULT CURRENT_TIMESTAMP	NOT NULL,
	CONSTRAINT "PK_REVIEW_IMAGE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_image_TO_review_image_1" FOREIGN KEY ("image_id") REFERENCES "image" ("id"),
	CONSTRAINT "FK_review_TO_review_image_1" FOREIGN KEY ("review_id") REFERENCES "review" ("id")
);

COMMENT ON COLUMN "review_image"."sort_order" IS '이미지 정렬 순서';

CREATE TABLE "member_favorite_restaurant" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_MEMBER_FAVORITE_RESTAURANT" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_member_favorite_restaurant_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id"),
	CONSTRAINT "FK_restaurant_TO_member_favorite_restaurant_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "member_favorite_restaurant"."id" IS 'SEQUENCE';

CREATE TABLE "subgroup_favorite_restaurant" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"subgroup_id"	BIGINT		NOT NULL,
	"restaurant_id"	BIGINT		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	CONSTRAINT "PK_SUBGROUP_FAVORITE_RESTAURANT" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_subgroup_favorite_restaurant_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id"),
	CONSTRAINT "FK_subgroup_TO_subgroup_favorite_restaurant_1" FOREIGN KEY ("subgroup_id") REFERENCES "subgroup" ("id"),
	CONSTRAINT "FK_restaurant_TO_subgroup_favorite_restaurant_1" FOREIGN KEY ("restaurant_id") REFERENCES "restaurant" ("id")
);

COMMENT ON COLUMN "subgroup_favorite_restaurant"."id" IS 'SEQUENCE';

CREATE TABLE "member_serach_history" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"keyword"	VARCHAR(100)		NOT NULL,
	"count"	BIGINT		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_MEMBER_SERACH_HISTORY" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_member_serach_history_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "member_serach_history"."id" IS 'SEQUENCE';

CREATE TABLE "batch_execution" (
	"id"	BIGINT		NOT NULL,
	"job_name"	VARCHAR(100)		NOT NULL,
	"execution_key"	VARCHAR(100)		NOT NULL,
	"status"	VARCHAR(20)		NOT NULL,
	"error_message"	VARCHAR(1000)		NULL,
	"started_at"	TIMESTAMP		NOT NULL,
	"finished_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_BATCH_EXECUTION" PRIMARY KEY ("id")
);

COMMENT ON COLUMN "batch_execution"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "batch_execution"."execution_key" IS 'yyyy-mm-dd-hh';
COMMENT ON COLUMN "batch_execution"."status" IS 'ENUM(''RUNNING'', ''SUCCESS'', ''FAILED'')';

CREATE TABLE "chat_room" (
	"id"	BIGINT		NOT NULL,
	"subgroup_id"	BIGINT		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_CHAT_ROOM" PRIMARY KEY ("id"),
	CONSTRAINT "FK_subgroup_TO_chat_room_1" FOREIGN KEY ("subgroup_id") REFERENCES "subgroup" ("id")
);

COMMENT ON COLUMN "chat_room"."id" IS 'SEQUENCE';

CREATE TABLE "chat_room_member" (
	"id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NOT NULL,
	"chat_room_id"	BIGINT		NOT NULL,
	"last_read_message_id"	BIGINT		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"updated_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_CHAT_ROOM_MEMBER" PRIMARY KEY ("id"),
	CONSTRAINT "FK_member_TO_chat_room_member_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id"),
	CONSTRAINT "FK_chat_room_TO_chat_room_member_1" FOREIGN KEY ("chat_room_id") REFERENCES "chat_room" ("id")
);

COMMENT ON COLUMN "chat_room_member"."id" IS 'SEQUENCE';

CREATE TABLE "chat_message" (
	"id"	BIGINT		NOT NULL,
	"chat_room_id"	BIGINT		NOT NULL,
	"member_id"	BIGINT		NULL,
	"type"	VARCHAR(20)		NOT NULL,
	"content"	VARCHAR(500)		NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_CHAT_MESSAGE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_chat_room_TO_chat_message_1" FOREIGN KEY ("chat_room_id") REFERENCES "chat_room" ("id"),
	CONSTRAINT "FK_member_TO_chat_message_1" FOREIGN KEY ("member_id") REFERENCES "member" ("id")
);

COMMENT ON COLUMN "chat_message"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "chat_message"."type" IS 'ENUM(''TEXT'', ''FILE'', ''SYSTEM'')';

CREATE TABLE "chat_message_file" (
	"id"	BIGINT		NOT NULL,
	"chat_message_id"	BIGINT		NOT NULL,
	"file_type"	VARCHAR(20)		NOT NULL,
	"file_url"	VARCHAR(500)		NOT NULL,
	"created_at"	TIMESTAMP		NOT NULL,
	"deleted_at"	TIMESTAMP		NULL,
	CONSTRAINT "PK_CHAT_MESSAGE_FILE" PRIMARY KEY ("id"),
	CONSTRAINT "FK_chat_message_TO_chat_message_file_1" FOREIGN KEY ("chat_message_id") REFERENCES "chat_message" ("id")
);

COMMENT ON COLUMN "chat_message_file"."id" IS 'SEQUENCE';
COMMENT ON COLUMN "chat_message_file"."file_type" IS 'ENUM(''IMAGE'')';



```