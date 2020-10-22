# Database Schema

## ```users```
| Column Name | Data Types | Details | 
| ----------- |:----------:| -------:|
| ```id``` | integer | not null, primary key |
| ```firstName``` | string | not null |
| ```lastName``` | string | not null |
| ```username``` | string | not null, unique, indexed |
| ```email``` | string | not null, unique, indexed |
| ```hashedPassword``` | string | not null |
| ```createdAt``` | datetime | not null |
| ```updatedAt``` | datetime | not null |   

## ```table```
| Column Name | Data Types | Details | 
| ----------- |:----------:| -------:|
| ```id``` | integer | not null, primary key |
| ```createdAt``` | datetime | not null |
| ```updatedAt``` | datetime | not null |  

## ```table```
| Column Name | Data Types | Details | 
| ----------- |:----------:| -------:|
| ```id``` | integer | not null, primary key |
| ```createdAt``` | datetime | not null |
| ```updatedAt``` | datetime | not null |  

## ```table```
| Column Name | Data Types | Details | 
| ----------- |:----------:| -------:|
| ```id``` | integer | not null, primary key |
| ```createdAt``` | datetime | not null |
| ```updatedAt``` | datetime | not null |  

## ```table```
| Column Name | Data Types | Details | 
| ----------- |:----------:| -------:|
| ```id``` | integer | not null, primary key |
| ```createdAt``` | datetime | not null |
| ```updatedAt``` | datetime | not null |  