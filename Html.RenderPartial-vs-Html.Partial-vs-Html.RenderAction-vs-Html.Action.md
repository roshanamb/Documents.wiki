Let we split this stuff in two ways based on binding the static and dynamic content like Render partial and Render Action.

Registering your filter in **_IoC Container_** is important otherwise we will get **_InvalidOperationException_**. Now we can use the above Filter either at the entire controller level or individual Action method level.

# Partial Vs RenderPartial
@Html.Partial(“Details”)  –  returns a String as an output
@{ Html.RenderPartial(“Details”); } –  returns void as an output

# Action Vs RenderAction
@Html.Action(“ActionName”, “ControllerName”) – returns a String as an output
@{ Html.RenderAction(“ActionName”, “ControllerName”); } –  returns void as an output

## Controller Level


## Action Method Level

>     [Route("api/[controller]")]
>     [ApiController]
>     public class HomeController: ControllerBase   {
>         [TypeFilter(typeof(ActionFilterExample))]
>         public ActionResult Get(int id)    {
>             return Ok();
>         }
>         public ActionResult Post(int id)     {
>             return Ok();
>         }
>     }

Please note we cannot apply both synchronous and asynchronous versions of the same filter in an application. Let's look into another example where we want to add a header to the response using the ResultFilter attribute.

>     public class ResultFilterExample : ActionFilterAttribute
>     {
>         private readonly string _name;
>         private readonly string _value;
>         public ResultFilterExample(string name, string value)     {
>             _name = name;
>             _value = value;
>         }
>         public override void OnResultExecuting(ResultExecutingContext context)      {
>             context.HttpContext.Response.Headers.Add(_name, new string[] { _value });
>             base.OnResultExecuting(context);
>         }
>     }

The above Filter can be used in the Controller like below

>     [Route("api/[controller]")]
>     [ApiController]
>     public class HomeController: ControllerBase {
>         [ResultFilterExample("Filter-Header", "Filter Value")]
>         public IActionResult Index() => Content("Examine the response headers using the F12 developer tools.");
>     }
﻿﻿
# Filter Default Order of Execution
A filter can be placed at the global level, Controller level, and Action Method level as well, and often it may happen we use multiple filters at multiple levels so the filter runs in the below-mentioned sequence.

Let we split this stuff in two ways based on binding the static and dynamic content like Render partial and Render Action.
    1. The before code of global filters.
       2. The before code of controller filters.
          3. The before code of action method filters.
          4. The after code of action method filters.
       5. The after code of controller filters.
    6. The after code of global filters.

The following example from mentioned [Link](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters) illustrates the order in which filter methods run for synchronous action filters:

![image](https://github.com/roshanamb/Documents/assets/11040128/304833f7-67cb-4087-9fc6-3502329bd879)

# Conclusion
The filter is important in the request pipeline as it allows us to hook different kinds of logic in a request life cycle like logging the request, validating the request, handling exceptions using the filter, etc... It is used in Classic ASP.Net Framework as well as ASP.Net Core. It can be used in projects types of both ASP.NET Core MVC and ASP.NET Core WebApi