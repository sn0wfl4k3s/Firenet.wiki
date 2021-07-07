# Query

Once you've instantiated the database context, there are two ways to construct queries. 

## First Way
The first ways is importing the namespaces 'Firenet' and 'System.Linq' and using the 'Query' from the own api google cloud invoking the method 'Query()' and using the methods that is avaible [here](https://googleapis.github.io/google-cloud-dotnet/docs/Google.Cloud.Firestore/api/Google.Cloud.Firestore.Query.html).

![image](https://user-images.githubusercontent.com/30809620/124674989-260e6080-de92-11eb-8036-728a00ac666d.png)


## Second Way

The second way is importing the namespace 'Firenet' and using the 'AsQueryable()'. But remember this method is experimental yet, be careful and test the results.

![image](https://user-images.githubusercontent.com/30809620/124678640-53124180-de99-11eb-8dd6-2ae4da41867d.png)


