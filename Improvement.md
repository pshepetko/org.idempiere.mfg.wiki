* 24.09.2019 Author:Ferry Irawan, Description:Fix core of MRP, CRP & RoutingService 
 , Commit [d615202](https://bitbucket.org/pshepetko/org.libero.mfg62/commits/a4cba2a5734c27ef363fe726c6aad3f17d300072)

Improve 1: Modify MRP Engine to support Make to stock scenario (BOM Type Current Active).

Improve 2: Improve impact of deletion MRP, such as: delete draft generated PR, reset PP Order ID at Sales Order, clear resource assignment, delete relevant MRP Record.

Improve 3: Fixed on updating MRP status, Sales Order status, DateFinishSchedule of Manufacturing Order.
 
Improve 4: Updating status(complete) of MRP related SO or PO when there are GR or GI transaction.

Improve 5: Synch duration calculation of manufacturing order with Routing Service and CRP Engine.

Improve 6: Run CRP results resource assignment.

Improve 7: Fixed on updating DateStartSchedule of backward and forward CRP Run.

* 27.09.2019 Author:Ferry Irawan, Description:MRP run synch with Calculate Material Plan, bug fixed & single scheduling logic using CRP engine , Commit [1f32e88](https://bitbucket.org/pshepetko/org.libero.mfg62/commits/1f32e8888ae1dc1e322e91643badce2714f223ef) , [71875dd](https://bitbucket.org/pshepetko/org.libero.mfg62/commits/71875ddfef8f5e20d2b025362b5d45f2d51db897) , [d28c961](https://bitbucket.org/pshepetko/org.libero.mfg62/commits/d28c961846cf78c19ddf4bad7ebc6b76af00679d) , [6869962](https://bitbucket.org/pshepetko/org.libero.mfg62/commits/6869962c76582d8c54302b80e1df5d7b8ee390aa)

Improve 1: Synch Both MRP Run and Calculate Material Plan. Single logic scheduling using CRP engine.

Improve 2: Improve form Order Receipt Issue + input actual Start Date, add lookup, datetime of MovementDate.

[Return to Main page](https://github.com/pshepetko/org.idempiere.mfg/wiki)