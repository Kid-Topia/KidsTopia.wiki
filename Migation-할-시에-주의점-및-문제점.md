1. Migation 객체 생성 후 db 빌드시에 넣어줘야 함

`val MIGRATION_1_2 = object : Migration(1, 2) {    override fun migrate(database: SupportSQLiteDatabase) {        database.execSQL("ALTER TABLE video_table ADD COLUMN 'isLikedDate' TEXT")    }}`
<pre>
<code>
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(database: SupportSQLiteDatabase) {
				// 테이블 정보 CRUD
    }
}
Room.databaseBuilder(context, db::class.java, "dbName")
    .addMigrations(MIGRATION_1_2)
    .build()
</code>
</pre>

2. sql문 작성시 타입을 sql 형식으로 작성
    
    ex) `database.execSQL("ALTER TABLE video_table ADD COLUMN 'isLikedDate' TEXT")`
    
    String → TEXT

3. 버전업을 통해 Migration 수행이 된 버전을 가져옴
`@Database(entities = [MyFavoriteVideoEntity::class], exportSchema = false, version =2` 

4. 테이블 수정시 @Entity 어노테이션이 붙은 엔터티 수정,
테이블 생성시 @Database 어노테이션에 엔티티 정보 추가

5. 테이블 속성 추가시 Default값을 지정하거나 Null 허용을 해주어야 함

위의 기능중 하나라도 수행이 이루어지지 않을때 예외가 발생한다.