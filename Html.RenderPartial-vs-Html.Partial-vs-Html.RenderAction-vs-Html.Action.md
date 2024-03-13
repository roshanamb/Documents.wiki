Let we split this stuff in two ways based on binding the static and dynamic content like Render partial and Render Action.

## Partial Vs RenderPartial
* @Html.Partial(“Details”)  –  returns a String as an output
* @{ Html.RenderPartial(“Details”); } –  returns void as an output

## Action Vs RenderAction
* @Html.Action(“ActionName”, “ControllerName”) – returns a String as an output
* @{ Html.RenderAction(“ActionName”, “ControllerName”); } –  returns void as an output

**RenderPartial** will render the view on the _same controller_. But **RenderAction** will execute the _action method_ , then builds a model and returns a view result.

**Render Partial** : Use Html.Partial when you are rendering static content.

**Action Partial** : Use Html.Action when handling dynamic Content/data.

**Html.Partial**   : Display a static menu for all users from the partial view, then we can use Render partial. @Html.Partial(“_partialName”, model)

**Html.Action**    : If we need to display different menu items based on the user level, then we can use Action Partial.


## Difference :
1) **_@Html.RenderPartial_** & **_@Html.RenderAction_** is the best practice to use in most cases because o/p has been written in same TextWriter object.

2) **_@Html.Partial_** and **_@Html.Action_** methods create their own TextWriter instances at every time and buffer all their content into memory.

3) **_@Html.Action_** and **_@Html.RenderAction_** method is the best choice when you want to **cache a partial view**.
   **_@Html.Partial_** and **_Html.RenderPartial_** method is the best choice when you want to **load new view**.

4) Return type for**_ @Html.Partial_** & **_Html.Action_** is **string**.**_ @Html.RenderAction_** and **_Html.RenderPartial_** returns **void**

5) **_@Html.Partial_** and **_@Html.Action_** will useful when assign the content into a variable for other purpose.
