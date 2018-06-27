# Why?
There are so many other database solutions out there. [LiteDB](https://github.com/mbdavid/LiteDB), [MongoDB](https://www.mongodb.com/), and [Redis](https://redis.io/) to name a few. Why should I be re-inventing the wheel by making yet another database engine?

* **Overhead**

Other database engines use up a lot more space then StringDB does. StringDB minimizes the amount of overhead to maximize the amount of your stuff.

* **RAM usage**

Other database engines use quite a lot of ram. Redis **embeds the database in RAM**, LiteDB uses around 100 MB in my testing, MongoDB uses around 60 MB in my testing, whereas StringDB only uses 3 MB of ram. How wonderful! It lacks in speed due to the lack of cacheing, but when you have a databae that has 10 GB of data, it's very helpful that you can still seek through it, without RAM problems.

* **Serverless**

By being a single DLL file, you can easily include it in any C# application. By being serverless, you don't have to have any hassle of connecting to a server, setting up ports, or anything. It just works!

* **Built for collection**

StringDB is designed for environments where what you're doing is a whole lot of collection. (DBDownloader)[https://github.com/SirJosh3917/DBDownloader] uses StringDB to download and store items from PlayerIO. In collection environments, you need to be able to insert all of the elements, and read them back.

## Design Principals
StringDB has it's core principals that it follows and strives to maintain at all costs.

* It's ridiculously easy to setup.

This means that you can just install the nuget package, and go. You shouldn't have to go to the documentation to learn how to make a database, it's just right there!
* It's ridiculously easy to use.

Don't bother with tables and values, or anything of that sort. Intellisense should be the only thing you need.
* It's ridiculously light on space.

The amount of StringDB bytes to your actual database objects should be minimal. StringDB strives to be as small as it can.

* All of it going to be iterated over

Since StringDB is designed to be used in collection environments, the end user is going to be iterating over the entire database. That should be as quick as possible.