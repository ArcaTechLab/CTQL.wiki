```csharp
using CTQL_Engine;

//First we need to create the engine
EngineProxy engine = new EngineProxy();

//In case we need to check what the engine is doing
engine.log = true; 

//CTQL query that will be transformed to SQL
string query = "table_data col1 col3 col4 = 'test' and col5 ~ 'abc' or col5 ~ 'cba' col6 col7 = 'dce'";

//Transformed SQL query
string sql = engine.CTQL_SQL(query);

//Lets see what the result is
Console.WriteLine(sql);
```