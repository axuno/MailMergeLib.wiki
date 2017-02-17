The ```{placeholders}``` and the formatting capabilities allows separation of code and design. In order to change the content of an email just change the template file(s) for the plain or HTML text and you're done without a need to touch your code, as long as the data source is the same.

Generally, formatting of ```{placeholders}``` is fully compatible with ```string.Format``` by means of [SmartFormat.Net](https://github.com/scottrippey/SmartFormat.NET) which is built into MailMergeLib. But SmartFormat.Net has a lot of extensions which go far beyond ```string.Format```.

Simple Examples:
* ```"{Date:yyyy-MM-dd}"```  for a variable of type DateTime
* ```"You are visitor number {NumOfVisitors}"```  for a variable of type int
* ```"{Name} from {Address.City}, {Address.State}"```  for a variable which is an instance of class "user"

Extended Examples:
* ```"You have {emails.Count} new {emails.Count:message|messages}"``` - pluralization
* ```"{Users:{Name}|, |, and } liked your comment"``` - a list of users
* ```"{Name:choose(null|):N/A|empty|{Name}}"``` - assuming an object with property "Name" which can be null, empty or a string


For details please refer to the **[SmartFormat Wiki](https://github.com/scottrippey/SmartFormat.NET/wiki)**.
