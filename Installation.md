## How to run this server?

### First step
#### Clone this repo

```
git clone https://github.com/OdilonDamasceno/dinowss.git
```

### Second step 

#### Set the enviroment file

In this repo you can see a `.env.example` rename it to `.env` and set the `JWT` to a random string. This will be your private key on creation of jwt.

#### Run an MongoDB server
> For while only MongoDB internal server can be used.

Then set `MONGODB` to address server, for example `mongodb://localhost:27017`.
