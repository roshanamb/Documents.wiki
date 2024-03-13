When an object in a **TempDataDictionary** is read, it will be marked for deletion at the end of that request. That means if you put something on TempData like

>     TempData["value"] = "someValueForNextRequest";

And on another request you access it, the value will be there but as soon as you read it, the value will be marked for deletion:

>     //second request, read value and is marked for deletion
>     object value = TempData["value"];
>
>     //third request, value is not there as it was deleted at the end of the second request
>     TempData["value"] == null

The Peek and Keep methods allow you to read the value without marking it for deletion. Say we get back to the first request where the value was saved to TempData.

With Peek you get the value without marking it for deletion with a single call, see [msdn](http://msdn.microsoft.com/en-us/library/system.web.mvc.tempdatadictionary.peek(v=vs.118).aspx):

>     //second request, PEEK value so it is not deleted at the end of the request
>     object value = TempData.Peek("value");
>     
>     //third request, read value and mark it for deletion
>     object value = TempData["value"];

With Keep you specify a key that was marked for deletion that you want to keep. Retrieving the object and later on saving it from deletion are 2 different calls. See [msdn](http://msdn.microsoft.com/en-us/library/ee703497(v=vs.118).aspx)

>     //second request, get value marking it from deletion
>     object value = TempData["value"];
>     //later on decide to keep it
>     TempData.Keep("value");
>     
>     //third request, read value and mark it for deletion
>     object value = TempData["value"];
You can use Peek when you always want to retain the value for another request. Use Keep when retaining the value depends on additional logic.
You have 2 good questions about how TempData works [here](https://stackoverflow.com/questions/12815739/tempdata-wont-destroy-after-second-request) and [here](https://stackoverflow.com/questions/14891744/tempdata-implementation-changes-reasons-for-the-change)

**********************************************************************************************************

**TempData** is also a dictionary object that stays for the time of an HTTP Request. So, TempData can be used to _maintain data between one controller action to the other controller action_.

TempData is used to check the null values each time. TempData contain two method **keep()** and **peek()** for maintain data state from one controller action to others.

When _**TempDataDictionary**_ object is read, At the end of request marks as deletion to current read object.

The **keep()** and **peek()** method is used to read the data without deletion the current read object.

You can use **Peek()** when you always want to hold/prevent the value for another request. You can use **Keep()** when prevent/hold the value depends on additional logic.

Overloading in **TempData.Peek()** & **TempData.Keep()** as given below.

**TempData.Keep()** have _2 overloaded methods_.

1. **void keep()**           : That menace all the data not deleted on current request completion.
1. **void keep(string key)** : persist the specific item in TempData with help of name.

**TempData.Peek()** _no overloaded methods_.

object **peek(string key)** : return an object that contain items with specific key without making key for deletion.
Example for return type of **TempData.Keep()** & **TempData.Peek()** methods as given below.

* public void Keep(string key) { _retainedKeys.Add(key); }
* public object Peek(string key) { object value = values; return value; }

**********************************************************************************************************

Tempdata helps to preserve values for a single request and CAN ALSO preserve values for the next request depending on 4 conditions”.
If we understand these 4 points you would see more clarity.Below is a diagram with all 4 conditions, read the third and fourth point which talks about Peek and Keep.

![](https://i.stack.imgur.com/5F1ta.png)

**Condition 1 (Not read):-** If you set “TempData” inside action and you do not read it in your view then “TempData” will be persisted for next request.

**Condition 2 (Normal Read) :-** If you read the “TempData” normally like the below code it will not persist for the next request.
>     string str = TempData["MyData"]; //Even if you are displaying it’s a normal read like the code below.
>     @TempData["MyData"];

**Condition 3 (Read and Keep) :-** If you read the “TempData” and call the “Keep” method it will be persisted.
>     @TempData["MyData"];
>     TempData.Keep("MyData");

**Condition 4 ( Peek and Read) :-** If you read “TempData” by using the “Peek” method it will persist for the next request.
string str = TempData.Peek("Td").ToString();

Reference :- http://www.codeproject.com/Articles/818493/MVC-Tempdata-Peek-and-Keep-confusion