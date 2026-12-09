> Pinned source for Grafana v13.4.0: [docs/sources/visualizations/dashboards/build-dashboards/manage-library-panels/index.md](https://github.com/grafana/grafana/blob/4382f47d9e675888cc1d547a3c6dd559b255a358/docs/sources/visualizations/dashboards/build-dashboards/manage-library-panels/index.md)

# Manage library panels

A library panel is a reusable panel that you can use in any dashboard. When you make a change to a library panel, that change propagates to all instances of where the panel is used. Library panels streamline reuse of panels across multiple dashboards.

You can save a library panel in a folder alongside saved dashboards.

## Role-based access control

You can control permissions for library panels using [role-based access control (RBAC)](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/access-control/). RBAC provides a standardized way of granting, changing, and revoking access when it comes to viewing and modifying Grafana resources, such as dashboards, reports, and administrative settings.

## Create a library panel

Library panels can be reused in different dashboards throughout Grafana. When you create a library panel, the panel on the source dashboard is converted to a library panel as well. You need to save the original dashboard once a panel is converted.

To create a library panel, follow these steps:

1. Select **Editing** in the dashboard mode drop-down list.
2. Hover over any part of the panel you want to share to display the actions tooltip.
3. Click the **More actions** menu icon and select **More > New library panel**.
4. In the **Library panel name** field, enter the name.
5. In the **Save in folder** drop-down list, select the folder in which to save the library panel. By default, the root level is selected.
6. Click **Create library panel** to save your changes.
7. Click **Save**.
8. (Optional) Enter a description of the changes you've made.
9. Click **Save**.
10. Select **Viewing** in the dashboard mode drop-down list.

After you've created it, you can modify the library panel using any dashboard on which it appears. After you save the changes, all instances of the library panel reflect these modifications.

## Add a library panel to a dashboard

Add a Grafana library panel to a dashboard when you want to provide visualizations to other dashboard users.

To add a library panel, follow these steps:

1. Click **Dashboards** in the main menu.

2. Click **New** and select **New dashboard** in the drop-down list.

3. On the empty dashboard, click or drag the panel onto the dashboard.

4. Click **Use library panel**.

   The **Add panel from panel library** drawer opens.

5. Filter the list or search to find the panel you want to add.

6. Click a panel to add it to the dashboard.

7. Click **Save**.

8. (Optional) Enter a description of the changes you've made.

9. Click **Save**.

## Unlink a library panel

Unlink a library panel when you want to make a change to the panel and not affect other instances of the library panel.

To unlink a library panel, follow these steps:

1. Click **Dashboards** in the main menu.
2. Click **Library panels**.
3. Select a library panel that is being used in dashboards.
4. Click the panel you want to unlink.
5. In the dialog box, select the dashboard from which you want to unlink the panel.
6. Click **View panel in \<dashboard name>**.
7. Select **Editing** in the dashboard mode drop-down list.
8. Hover over any part of the panel you want to unlink to display the actions tooltip.
9. Click the **More actions** menu icon and select **More > Unlink library panel**.
10. Click **Yes, unlink**.
11. Click **Save**.
12. (Optional) Enter a description of the changes you've made.
13. Click **Save**.

Alternatively, if you know where the library panel is being used, you can go directly to that dashboard and start at step 7.

## Replace a library panel

To replace a library panel with a different one, follow these steps:

1. Click **Dashboards** in the main menu.
2. Click **Library panels**.
3. Select a library panel that is being used in different dashboards.
4. Click the panel you want to unlink.
5. In the dialog box, select the dashboard from which you want to unlink the panel.
6. Click **View panel in \<dashboard name>**.
7. Select **Editing** in the dashboard mode drop-down list.
8. Hover over any part of the panel you want to unlink to display the actions tooltip.
9. Click the **More actions** menu icon and select **More > Replace library panel**.
10. Select the replacement library panel.
11. Click **Save**.
12. (Optional) Enter a description of the changes you've made.
13. Click **Save**.
14. Select **Viewing** in the dashboard mode drop-down list.

Alternatively, if you know where the library panel that you want to replace is being used, you can go directly to that dashboard and start at step 7.

## View a list of library panels

You can view a list of available library panels and see where those panels are being used.

To view and manage library panels, follow these steps:

1. Click **Dashboards > Library panels** in the main menu.

   You can see a list of previously defined library panels.

![Library panels page with list of library panels](https://grafana.com/media/docs/grafana/panels-visualizations/screenshot-library-panel-list-9-5.png)

1. Search for a specific library panel if you know its name.

   You can also filter the panels by folder or type.

2. Click the panel to see if it's being used in any dashboards.

3. (Optional) If the library panel is in use, select one of the dashboards using it.

4. (Optional) Click **View panel in \<dashboard name>** to see the panel in context.

## Delete a library panel

To delete a library panel that you no longer need, follow these steps:

1. Click **Dashboards > Library panels** in the main menu.
2. Click the delete icon next to the library panel name.
3. Click **Delete**.
