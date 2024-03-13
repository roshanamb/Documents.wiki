Let we split this stuff in two ways based on binding the static and dynamic content like Render partial and Render Action.

## Partial Vs RenderPartial
* @Html.Partial(“Details”)  –  returns a String as an output
* @{ Html.RenderPartial(“Details”); } –  returns void as an output

## Action Vs RenderAction
* @Html.Action(“ActionName”, “ControllerName”) – returns a String as an output
* @{ Html.RenderAction(“ActionName”, “ControllerName”); } –  returns void as an output

The following example from mentioned [Link](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters) illustrates the order in which filter methods run for synchronous action filters:

![image](https://github.com/roshanamb/Documents/assets/11040128/304833f7-67cb-4087-9fc6-3502329bd879)

# Conclusion
The filter is important in the request pipeline as it allows us to hook different kinds of logic in a request life cycle like logging the request, validating the request, handling exceptions using the filter, etc... It is used in Classic ASP.Net Framework as well as ASP.Net Core. It can be used in projects types of both ASP.NET Core MVC and ASP.NET Core WebApi