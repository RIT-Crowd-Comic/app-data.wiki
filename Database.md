# Initial Setup 
1. Follow [Prisma's Data Guide](https://www.prisma.io/dataguide/postgresql/setting-up-a-local-postgresql-database) to install Postgres on your machine
    - Be sure to make your password something easy to type, such as `qwe` since you will be typing it a lot.
    - **Windows users**  have the option of running `psql` through the command prompt. This is for those who tire of reopening `SQL Shell` every time they need to restart the database. 
        1. Put the following paths inside your system PATH environment variables: 
            - `C:\Program Files\PostgreSQL\[postgres version]\bin`
            - `C:\Program Files\PostgreSQL\[postgres version]\lib`
        2. Run the command prompt and type `psql`, you should be prompted to put your password in.

# Set Up Local Database
1. open the `psql` tool and just hit enter to default everything (optionally create username/password)
2. `\list`
3. `CREATE DATABASE lower_case_name;`
4. `\list` - review the new database you just created
5. Test out any SQL queries you want with the new database
`\?` or `\help` to check out additional commands

Note: ALL SQL COMMANDS END IN A `;` (this also means you can spread queries over several lines, as long as the last one has a semicolon)
** **
