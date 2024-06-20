## Initial Setup 
1. Follow [Prisma's Data Guide](https://www.prisma.io/dataguide/postgresql/setting-up-a-local-postgresql-database) to install Postgres on your machine
    - Be sure to make your password something easy to type, such as `qwe` since you will be typing it a lot.
    - **Windows users**  have the option of running `psql` through the command prompt. This is for those who tire of reopening `SQL Shell` every time they need to restart the database. 
        1. Put the following paths inside your system PATH environment variables: 
            - `C:\Program Files\PostgreSQL\[postgres version]\bin`
            - `C:\Program Files\PostgreSQL\[postgres version]\lib`
        2. Run the command prompt and type `psql`, you should be prompted to put your password in.

## Set Up Local Database
1. open the `psql` tool and just hit enter to default everything (optionally create username/password)
2. `\list`
3. `CREATE DATABASE lower_case_name;`
4. `\list` - review the new database you just created
5. Test out any SQL queries you want with the new database
`\?` or `\help` to check out additional commands

Note: ALL SQL COMMANDS END IN A `;` (this also means you can spread queries over several lines, as long as the last one has a semicolon)
** **

## Creating a Model
All models are contained in [src/database/models/](/RIT-Crowd-Comic/app-data/tree/main/src/database/models/).
All models should have the following exports
- `define()` - a function to initialize the model
- `Model` - a reference to the model
- `IModel` [optional] - a reference to the model interface 

After creating a model, it is recommended to add the exports to [src/database/models/index.ts](/RIT-Crowd-Comic/app-data/tree/main/src/database/models/index.ts).

Models can be created in one of two ways: using [`Model.init`](https://sequelize.org/docs/v6/other-topics/typescript/#the-case-of-modelinit) or [`Sequelize.define`](https://sequelize.org/docs/v6/other-topics/typescript/#usage-of-sequelizedefine). For example, the `User` model is created using `Sequelize.define`. 

```ts
// src/database/models/user.model.ts
interface IUser extends Model<InferAttributes<IUser>, InferCreationAttributes<IUser>> {
    id: CreationOptional<string>,
    username: string,
    display_name: string,
    email: string,
    password: string,
}

// This is the User model instance we'll be exporting
let User: ModelStatic<IUser>;

const define = (sequelize: Sequelize): void => {
    User = sequelize.define<IUser>(
        'user',
        {
            // id: {} is required
            username: {
                type: DataTypes.STRING,
                allowNull: false,
                unique: true,
                validate: {
                    // username can contain any of the following characters, with length 8-20
                    is: /^[a-zA-Z0-9!@#$%^&*()\-=_+\[\]\{\}]{8,20}$/
                }
            },
            // ... additional properties
        }
    );
}

export { User, define, type IUser }

```


## Creating Queries

## Testing Queries

