## Introduction
ViewData and ViewBag are used for the same purpose --  to transfer data from controller to view.  
ViewData is nothing but a dictionary of objects and it is accessible by string as key. ViewData is a property of controller that exposes an instance of the ViewDataDictionary class. 

ViewBag is very similar to ViewData. ViewBag is a dynamic property (dynamic keyword which is introduced in .net framework 4.0). 
ViewBag is able to set and get value dynamically and able to add any number of additional fields without converting it to strongly typed. 
ViewBag is just a wrapper around the ViewData.

TempData is a dictionary which is derived from TempDataDictionary class. TempData is stored data just like live session for short time. TempData keeps data for the time of HTTP Request, which means that it holds data between two consecutive requests. TempData helps us to transfer data between controllers or between actions. TempData internally use Session variables. Note that TempData is only work during the current and subsequent request. It is generally used to store one time messages. With the help of the TempData.Keep() method we can keep value in TempData object after request completion.

## ViewData Example
 
>      //Controller Code
>      public ActionResult Index() {
>            List<string> Student = new List<string>(); Student.Add("Jignesh");
>            ViewData["Student"] = Student;
>            return View();
>      }
>      //page code
>      <ul>
>          <% foreach (var student in **ViewData["Student"] as List<string>**) { %>
>          <li><%: student%></li>
>          <% } %>
>      </ul>

## ViewBag Example
 
>      //Controller Code
>      public ActionResult Index(){
>            List<string> Student = new List<string>(); Student.Add("Jignesh");
>            ViewBag.Student = Student;
>            return View();
>      }
>      //page code
>      <ul>
>          <% foreach (var student in **ViewBag.Student**){ %>
>          <li><%: student%></li>
>          <% } %>
>      </ul>

## TempData Example
 
>       //Controller Code
>       public ActionResult Index() {
>           List<string> Student = new List<string>();
>           Student.Add("Jignesh");
>           TempData["Student"] = Student;
>           return View();
>       }
>       //page code
>       <ul>
>           <% foreach (var student in TempData["Student"] as List<string>){ %>
>           <li><%: student%></li>
>           <% } %>
>       </ul>

## ViewData VS ViewBag VS TempData

| ViewData  | ViewBag | TempData |
| --- | --- | --- |
| It is Key-Value Dictionary collection  | It is a type object  | It is Key-Value Dictionary collection |
| ViewData is a dictionary object and it is property of ControllerBase class  | ViewBag is Dynamic property of ControllerBase class.  | TempData is a dictionary object and it is property of controllerBase class.   |
| ViewData is Faster than ViewBag | ViewBag is slower than ViewData | NA |
| Type Conversion code is required while enumerating | In depth, ViewBag is used dynamic, so there is no need to type conversion while enumerating. | Type Conversion code is required while enumerating |
| Its value becomes null if redirection has occurred. | Same as ViewData | TempData is used to pass data between two consecutive requests. |
| It lies only during the current request. | Same as ViewData | TempData only works during the current and subsequent request |

## Conclusion
We have three options: ViewData, ViewBag and TeampData for passing data from controller to view and in next request. 
ViewData and ViewBag are almost similar and it helps us to transfer the data from controller to view whereas TempData also works during the current and subsequent requests.