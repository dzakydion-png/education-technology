- Clone repo challenge
- Buat branch
- npm init -y
- Buat .gitignore dan diisi `node_modules`

- Install package yang dibutuhkan
    - npm i express ejs pg sequelize

- Dev dependecies
    - npm i -D nodemon sequelize-cli

-----------------------------------------

## SEQUELIZE

1. npx sequelize-cli init
    - Ini akan membuat 4 folder:
        - config (config.json)
        - migrations (kosong)
        - models (index.js)
        - seeders (kosong)

2. Atur config.json
```json
{
  "development": {
    "username": "postgres",      // <-- username postgres
    "password": "postgres",      // <-- password postgres
    "database": "db-sequelize",  // <-- nama database
    "host": "127.0.0.1",         // <-- Antara 127.0.0.1 atau localhost
    "dialect": "postgres"        // <-- postgres karena kita pakai postgres
  }
}
```

3. Setelah atur config.json bisa buat database dengan command:
    - npx sequelize-cli db:create

4. Buat model
- npx sequelize-cli model:create --name Band --attributes name:string,debutyear:integer,domisili:string

npx sequelize-cli model:create --name StartUps --attributes startUpName:string,founderName:string,dateFound:date,educationOfFounder:string,roleOfFounder:string,IncubatorId:integer

npx sequelize-cli model:create --name Incubators --attributes name:string,code:string,location:string,level:string

- Untuk tipe data, umumnya pakai
  - string
  - integer
  - float (angka decimal)
  - boolean
  - date

- Docs data type: https://sequelize.org/docs/v6/core-concepts/model-basics/#data-types

---

5. Untuk menjalankan semua migration yang belum dijalankan:
  - npx sequelize-cli db:migrate

6. Untuk undo migration yang sudah dijalankan:
  - npx sequelize-cli db:migrate:undo:all



- Docs list query interface untuk kebutuhan migration
  - https://sequelize.org/api/v6/class/src/dialects/abstract/query-interface.js~queryinterface

- Undo 1 migration
  - npx sequelize-cli db:migrate:undo --name <namaFileMigration>
  - contoh: npx sequelize-cli db:migrate:undo --name 20251113025143-add-totalPersonil

---

7. Seeding
  - npx sequelize-cli seed:create --name seed-Band

  - Ambil data dari json pakai fs.readFile

  - Jalanin seeding pakai command:
    - npx sequelize-cli db:seed:all 

  - Undo semua seeding:
    - npx sequelize-cli db:seed:undo:all

  - Undo 1 seeding:
    - npx sequelize-cli db:seed:undo --seed <namaFileSeeding>




## Lecture siang

- List static method model sequelize:
  - https://sequelize.org/api/v6/class/src/model.js~model
  - Example: https://sequelize.org/docs/v6/core-concepts/model-querying-basics/

- List sequelize operator:
  - https://sequelize.org/docs/v6/core-concepts/model-querying-basics/#operators