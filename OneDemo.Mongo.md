# Objectives
This project aims to demonstrate using MongoDb to persist data.

# Getting Started
1. Install and run MongoDb locally
```bash
brew tap mongodb/brew
brew install mongodb-community@4.2
brew services start mongodb-community@4.2
mongo
```
2. Create database and seed some data in the mongo shell
```bash
use BookstoreDb
db.createCollection('Books')
db.Books.insertMany([{'Name':'Design Patterns','Price':54.93,'Category':'Computers','Author':'Ralph Johnson'}, {'Name':'Clean Code','Price':43.15,'Category':'Computers','Author':'Robert C. Martin'}])
exit
```
3. Create an ASP.NET Web API project

# Using MongoDb
1. To use mongo db, we have to install the following package
```bash
dotnet add package MongoDB.Driver
```
2. Prepare the domain model `Book` with a string property `Id` and `[BsonId`] attribute.
3. Include the configuration in `appsettings.json`file and retrieved it at `StartUp`.
4. Create a `BookService` class to initialise MongoDb client and perform CRUD. This service class will be used by the controller. Note: the scope has to be singleton as recommended by MongoDb.
 
