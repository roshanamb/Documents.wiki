### Interview Questions
<details>
  <summary>Entity Framework No Tracking</summary>

### To stop tracking changes in Entity Framework Core (EF Core), you can detach entities from the DbContext or use a query that doesn't track entities. 
## Few approaches:

## 1. Use AsNoTracking

When querying data, you can use the **AsNoTracking** method to ensure EF Core does not track the entities.
This is particularly useful for read-only operations where you don't need EF Core to track changes.

    var data = await context.YourDbSet
                     .AsNoTracking()
                     .ToListAsync();

## 2. Detach Entities Manually

If an entity is already being tracked and you want to stop tracking it, you can detach it using the **ChangeTracker**.
This explicitly removes the entity from the tracking system.

     var entity = context.YourDbSet.Find(id);
     context.Entry(entity).State = EntityState.Detached;

## 3. Disable Tracking Globally

You can configure EF Core to disable tracking globally for all queries by default. This is done in the **OnConfiguring** method or when setting up the **DbContext**:

    optionsBuilder.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);


**However, be cautious with this approach as it applies to all queries**, and you may need to explicitly enable tracking for specific cases.
These methods allow you to control tracking behavior in EF Core based on your application's requirements.

</details>

***