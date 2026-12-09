> Pinned source for Grafana v13.4.0: [docs/sources/visualizations/panels-visualizations/configure-panel-options/index.md](https://github.com/grafana/grafana/blob/4382f47d9e675888cc1d547a3c6dd559b255a358/docs/sources/visualizations/panels-visualizations/configure-panel-options/index.md)

# Configure panel options

There are settings common to all visualizations, which you set in the **Panel options** section of the panel editor pane. The following sections describe these options as well as how to set them.

## Panel options

Set the following options to provide basic information about a panel and define basic display elements:

| Option                                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Title                                        | Text entered in this field appears at the top of your panel in the panel editor and in the dashboard. You can use [variables you have defined](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/variables/) or [built-in variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/variables/built-in-variables).                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [Description](#description-field-formatting) | <p>Add a description to a panel to share with users any important information about it, such as its purpose. Text entered in this field appears in a tooltip in the upper-left corner of the panel.</p><p>Conversely, toggle on the **As subtitle** switch to display the description just below the panel title instead. You can use [variables you have defined](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/variables/) or dashboard-scoped [built-in variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/variables/built-in-variables) (such as `$__from`, `$__to`, `$__dashboard`, `$__org`, and `$__user`). Query-scoped built-in variables (such as `$__interval` and `$__interval_ms`) are not available in this field.</p> |
| Transparent background                       | Toggle this switch on and off to control whether or not the panel has the same background color as the dashboard.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Panel links                                  | Add [links to the panel](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/manage-dashboard-links/#panel-links) to create shortcuts to other dashboards, panels, and external websites. Access panel links by clicking the icon next to the panel title.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Repeat options                               | Set whether to repeat the panel for each value in the selected variable. For more information, refer to [Configure repeating panels](#configure-repeating-panels).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Show/hide rules                              | Set whether to show or hide panels based on various rules. For more information, refer to [Show/hide rules](#showhide-rules).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

You can use generative AI to populate the **Title** and **Description** fields with the [Grafana LLM plugin](https://grafana.com/docs/grafana-cloud/alerting-and-irm/machine-learning/configure/llm-plugin/), which is currently in public preview.
To enable this, refer to [Set up generative AI features for dashboards](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

### Description field formatting

Grafana renders the **Description** field as [GitHub Flavored Markdown](https://github.github.com/gfm/) (GFM). You can use common Markdown and GFM features, including:

- **Emphasis**: `**bold**`, `_italic_`, and `~~strikethrough~~`
- **Structure**: headings, paragraphs, blockquotes, horizontal rules, bulleted and numbered lists
- **Code**: `` `inline code` `` and fenced code blocks
- **Links and media**: `[link text](https://example.com)` and images `![alt](https://example.com/image.png)`
- **Tables**: GFM-style pipe tables

The description appears in a tooltip, so short copy and basic formatting work best.
To break text into separate paragraphs, use an empty line between them, or use a list.

Grafana sanitizes the rendered HTML to reduce security risk and strips out or restricts arbitrary HTML, scripts, and many embedded elements, similar to Markdown in the [Text](https://grafana.com/docs/grafana/v13.4/panels-visualizations/visualizations/text/) visualization.

## Configure repeating panels

You can configure Grafana to dynamically add panels to a dashboard.
A dynamic panel is a panel that the system creates based on the value of a multi-value variable.
Variables dynamically change your queries across all panels in a dashboard.

To see an example of repeating panels, refer to [this dashboard with repeating panels](https://play.grafana.org/d/000000025/templating-repeated-panels?orgId=1).

For information about repeating rows and tabs, refer to [Configure repeat options](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/#configure-repeat-options).

**Before you begin:**

- Ensure that the query includes a multi-value variable.

To configure repeating panels, follow these steps:

1. Go to the dashboard you want to update and navigate to the panel you want to repeat.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Click the panel to open the sidebar.

# Create dashboards

Dashboards and panels allow you to show your data in visual form.
Each panel needs at least one query to display a visualization.

**Before you begin:**

- Ensure that you have the proper permissions. For more information about permissions, refer to [About users and permissions](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/).
- Understand the query language of the target data source.

> **Tip**
>
> The following directions guide you through building a dashboard from the empty state.
> You can also start from templates, including custom templates created by your organization, or suggestions.
> For more information, refer to [Create dashboards from templates and suggestions](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/).

## Create a dashboard

To create a dashboard, follow these steps:

1. Click **Dashboards** in the main menu.
2. Click **New** and select **New dashboard**.
3. Do one of the following:
   - Create a dashboard with Grafana Assistant by describing what you want to build. You can also [attach a template](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#start-from-an-empty-dashboard) for Assistant to adapt (public preview only). Make sure to save your dashboard.
   - Click **+ Add visualization**. Then proceed to the next step.

![Empty dashboard](https://grafana.com/media/docs/grafana/dashboards/screenshot-empty-dashboard-v13.4.png)

1. On the new panel, select one of the following options:

   - **Configure visualization**: Opens panel edit mode with the default data source for your instance preselected. Configure a query and set panel and visualization options.

   - **Use saved query**: Opens the **Saved queries** drawer. Select a query, and Grafana adds the panel with suggested visualization applied.

     Then, go to step 12.

   - **Use library panel**: Opens a drawer with a list of library panels. Select a library panel, and Grafana adds the panel.

     Then, go to step 12.

   > **Note**
   >
   > [Saved queries](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries) is only available on Grafana Enterprise and Grafana Cloud.

2. If you want to change the panel data source, in the **Queries** tab, click the **Data source** drop-down list and do one of the following:

   - Select one of your existing data sources.
   - Click **Open advanced data source picker** to select one of the Grafana [built-in special data sources](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources) or to configure a new data source (Admins only).

   For more information about data sources, refer to [Data sources](https://grafana.com/docs/grafana/v13.4/datasources/) for specific guidelines.

3. To create a query, do one of the following:
   - Write or construct a query in the query language of your data source.
   - Open the **Saved queries** drop-down menu and click **Replace query** to reuse a [saved query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries).

4. (Optional) To [save the query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#save-a-query) for reuse, click the **Saved queries** drop-down menu and select **Save query**.

5. Click **Refresh** to query the data source.

6. Select a suggested visualization or click **All visualizations** and select one from the full list.

![Visualization selector](https://grafana.com/media/docs/grafana/panels-visualizations/screenshot-viz-suggestions-v13.2.png)

Grafana displays a preview of your query results with the visualization applied.

For more information about configuring individual visualizations, refer to [Visualizations options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/).

1. (Optional) If the panel supports it, choose an option from the **Panel styles** section in the panel editor sidebar. Each style shows a live preview of how it changes the visualization. Clicking a style applies it to the panel.

   For more information about Panel styles, refer to the [Panel editor documentation](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-editor-overview/#panel-styles).

2. Refer to the following documentation for ways you can adjust panel settings.

   While not required, most visualizations need some adjustment before they properly display the information that you need.

   - [Configure standard options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-standard-options/)
   - [Visualization-specific options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/)
   - [Configure value mappings](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-value-mappings/)
   - [Configure thresholds](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-thresholds/)
   - [Override field values](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-overrides/)

3. Enter a title and description for the panel or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

4. Click **Save**.

5. Enter a title and description for the dashboard or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

6. Select a folder, if applicable.

7. Click **Save**

8. Click **Back**.

9. Select **Viewing** in the dashboard mode drop-down list.

## Dashboard edit

Now that you've created a basic dashboard, you can augment it with more options, which is explained in the following sections:

- [The sidebar and toolbar](#the-sidebar-and-toolbar): Learn about editing without leaving the dashboard.
- [Navigate using the content outline](#navigate-using-the-content-outline): Learn how to quickly navigate to any dashboard element with the content outline.
- [Edit a dashboard](#edit-a-dashboard): Learn how to edit a dashboard.
- [Undo and redo changes](#undo-and-redo-changes): Learn how to revert and reinstate changes while you edit.

### The sidebar and toolbar

The *sidebar* allows you to make changes without leaving the dashboard, by displaying options associated with the part of the dashboard that's in focus.

The *toolbar* is next to the sidebar, and it includes options that are useful to have available all the time.

The following image shows the parts of the sidebar and the toolbar.
Hover your cursor over the numbers to display descriptions of the toolbar options (descriptions also follow the image):

![An annotated image of the sidebar and toolbar](https://grafana.com/media/docs/grafana/dashboards/screenshot-edit-mode-imagemap-v13.3.2.png)

**Add new element**: Click to open the sidebar with add options. Click again to close. Edit mode only.

**Dashboard options**: Click the icon to open the sidebar and access dashboard options. Click again to close. Edit mode only.

**Feedback**: Submit feedback on the new editing experience. Edit mode only.

**Edit as code**: Edit the dashboard JSON. Click again to close. Edit mode only.

**Export**: Click to display [export](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/share-dashboards-panels/#export-dashboards) options.

**Content outline**: Navigate a dashboard using the [Content outline](#navigate-using-the-content-outline).

**Filters overview**: Open the filters overview drawer.

**Dashboard insights**: View [dashboard analytics](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/assess-dashboard-usage/) including information about users, activity, and query counts.

**Hide**: Click to hide the sidebar and toolbar.

The toolbar is displayed in both edit and view mode, but the **Dashboard options**, **Feedback**, and **Edit as code** icons aren't available in view mode.

The available configuration options in the sidebar differ depending on the selected dashboard element:

- **Dashboards**: High-level options are in the sidebar and further configuration options are in the **Settings** page.
- **Groupings (rows and tabs)**: All configuration options are available in the sidebar.
- **Panels**: High-level options are in the sidebar and further configuration options are in the **Edit panel** view.

#### Open the sidebar for an element

In edit mode, open the sidebar for an element or dashboard control by hovering over it to display the actions tooltip, and then click the element's settings icon.

This applies to:

- Panels
- Rows and tabs (groupings)
- Dashboard controls: filters, variables, annotations, and links

The actions tooltip is also displayed when keyboard focus moves onto the element.
Press `Tab` to move into the tooltip actions and `Escape` to close it.

You can also open the sidebar in the following ways, independent of an element:

- **Dashboard options icon**: Click the **Dashboard options** icon in the toolbar to open the sidebar with the dashboard options.
- **Adding a dashboard element**: When you add any dashboard element, the sidebar opens with the configuration options for the new element.
- **Edit auto layout**: When you try to resize a panel in an auto grid layout, click **Edit auto layout** to open the layout options in the sidebar.

When the sidebar is already open, selecting another element updates the sidebar to show that element's options.

#### Docked and undocked sidebar

You can choose to use the sidebar docked or undocked by clicking the **Dock/Undock** icon in the sidebar.
When the sidebar is docked, the content of the dashboard resizes to accommodate the sidebar.
When it's undocked, the sidebar floats on top of the dashboard content.
In edit mode, the sidebar is docked by default and in view mode, it's undocked.

> **Note**
>
> On mobile devices, the sidebar is docked by default in edit mode.

The following table describes how the sidebar behaves when docked or undocked in *edit mode*:

| Docked                                                                      | Undocked                                                                                   |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| After the sidebar is open, it remains open regardless of where you click.   | The sidebar closes if you don't select a dashboard element.                                |
| The sidebar displays dashboard options when you click the dashboard canvas. | The sidebar only displays dashboard options when you click the **Dashboard options** icon. |

When you dock or undock the sidebar, your choice is persisted for all dashboards you use in that Grafana instance, across sessions, by way of your browser's local storage.
You can clear this selection by clearing the following keys in your local storage:

- For view mode: `grafana.ui.sidebar.dashboard-view.docked`
- For edit mode: `grafana.ui.sidebar.dashboard.docked`

You can also resize both the sidebar and toolbar.
You can only resize the toolbar when the sidebar is closed and not docked, however, you can do so in view or edit mode.
Your resizing changes persist until you change them.

### Navigate using the content outline

The **Content outline** provides a tree-like structure that shows you all the parts of the dashboard and their relationships to each other, including panels, rows, tabs, and variables.
The outline also lets you quickly navigate the dashboard and is available in both view and edit modes (note that variables are only included in edit mode).

![Dashboard with outline open](https://grafana.com/media/docs/grafana/dashboards/screenshot-content-outline-v13.3.2.png)

To navigate the dashboard using the outline, follow these steps:

1. Navigate to the dashboard you want to view or update.

2. In the right toolbar, click the **Content outline** icon to open it.

3. Do one of the following:
   - Expand the outline to find the part of the dashboard you want to view or update.
   - Enter the name of the element in the outline search bar.

4. Click the tree item to navigate that part of the dashboard.

### Edit a dashboard

When you're editing a dashboard, clicking an element selects it and clicking it again clears the selection.
To open the sidebar for the element, hover over it and select the element's settings icon.

To edit a dashboard, follow these steps:

> **Note**
>
> Editing a dashboard, including building one with Grafana Assistant, isn't available on small screens

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:

   | Update                  | Action                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
   | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | Edit dashboard settings | Click the **Dashboard options** icon to access dashboard settings in the sidebar.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
   | Add more panels         | <p>Click the **Add new element** icon and select **Panel**.</p><p>You can also hover your cursor on the dashboard to display the **Add panel** button. This is helpful if you want to ensure that you add a new panel within a grouping.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
   | Add dashboard controls  | Click **Add new element** and select one of the following: <ul><li>[Filter and Group by](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-filters-and-group-by-controls)</li><li>[Variable](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables)</li><li>[Annotation query](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-annotation-queries)</li><li>[Link](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-links)</li></ul> |
   | Group panels            | Group panels in any of the following ways depending on your needs:<ul><li>Click the **Add new element** icon and select **Add row/Group into rows** or **Add tab/Group into tabs**.</li><li>Hover your cursor on the dashboard to display the **Group panels** button and select a grouping option.</li><li>Hold `Shift` and click the panels you want to group, and then select a grouping option from the sidebar or [the bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions).</li></ul><p>For more information on groupings, refer to [Panel groupings](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/).</p>                                  |
   | Edit panels             | <p>Hover your cursor over any part of a panel to display the [actions tooltip](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-overview/#actions-tooltip), which has the following options: **Edit visualization**, **Panel settings**, **Duplicate**, **Remove**, **Expand**, and **More actions**.</p><p>Click the **Edit visualization** icon to open the panel editor, or the **Panel settings** icon to access high-level panel options in the sidebar. To copy the panel, click the **More actions** menu icon and select **More > Copy**.</p>                                                                                                                                                           |
   | Delete multiple panels  | Hold `Shift` and click the panels you want to update, hover your cursor over one of them to display the [bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions), and then click **Delete**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
   | Edit dashboard controls | <p>Hover your cursor over any part of a dashboard control to display the actions tooltip, which has the following options: a settings icon, such as **Variable settings** or **Filter settings**, **Duplicate**, and **Delete**. Click the settings icon to access options in the sidebar. For some controls, the tooltip also includes an **Edit query** or **Edit values** option.                                                                                                                                                                                                                                                                                                                                                             |
   | Edit rows and tabs      | <p>Hover your cursor over any part of a row header or a tab to display the actions tooltip, which has the following options: **Row settings** or **Tab settings**, **Copy to clipboard**, **Duplicate**, and **Delete**.</p><p>Click **Row settings** or **Tab settings** to access grouping settings in the sidebar.</p>                                                                                                                                                                                                                                                                                                                                                                                                                        |
   | Change layouts          | Hover your cursor over a row or tab and click **Row settings** or **Tab settings**, or click the **Dashboard options** icon, to open the sidebar and access layout options. For more information, refer to [panel layout options](#panel-layouts).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
   | Undo or redo changes    | Click the **Undo** or **Redo** icon at the top of the dashboard, next to the **Save** button. For more information, refer to [Undo and redo changes](#undo-and-redo-changes).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

4. When you've finished making changes, click **Save**.

5. (Optional) Enter a description of the changes you've made.

6. Click **Save**.

7. Click **Back**, if needed.

8. Select **Viewing** in the dashboard mode drop-down list.

### Group and delete multiple panels with bulk actions

When you select more than one panel, you can group or delete them all at once, with the bulk actions menu.
This lets you make these changes directly on the dashboard, without opening the sidebar.

To group or delete multiple panels, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hold `Shift` and click each panel you want to select.

   A dotted blue line surrounds the selected panels.

4. Hover your cursor over any of the selected panels to display the actions tooltip.

   The tooltip shows the number of panels selected, including their [repeated instances](#configure-repeat-options).
   If you select only one panel that repeats, the tooltip displays single-panel options, and not bulk actions.

5. Choose one of the following:
   - **Group into row**: Moves the selected panels into a new row.
   - **Group into tab**: Moves the selected panels into a new tab.
   - **Delete**: Deletes all the selected panels.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save**.

9. Select **Viewing** in the dashboard mode drop-down list.

If you hover over a panel that isn't part of your selection, the tooltip displays single-panel options instead.

When grouping isn't available for your selection, for example because the selected panels are in different rows, hover your cursor over one of the selected panels to display a tooltip explaining why.

### Undo and redo changes

While you're editing a dashboard, you can revert a change with the **Undo** option and reinstate it with **Redo**.
The **Undo** and **Redo** icons are at the top of the dashboard, next to the **Save** button:

- Click the **Undo** icon to revert the most recent change.
- Click the **Redo** icon to reinstate the change you most recently reverted.

Grafana keeps up to 100 changes in the undo and redo history.
That means you can continue clicking **Undo** to keep undoing changes you've made, or **Redo** to keep reinstating changes, even if you've saved the dashboard.
Hover your cursor over the icons to display a tooltip with the change you're about to revert or reinstate:

[Screen recording of three changes being reverted and one reinstated](https://grafana.com/media/docs/grafana/dashboards/screenrecord-undo-redo-stack-v13.4.mp4)

While the undo and redo options aren't available when you're in the panel editor, you can undo and redo those panel changes when you go back to the dashboard.
If you make multiple changes to the panel before returning to the dashboard, all the changes are reverted or reinstated as a batch.

Keep the following undo and redo behavior in mind:

- **Options disabled when there are no changes**: **Undo** is disabled until you make a change, and **Redo** is disabled until you undo a change.
- **History resets in a new session**: You can't undo changes from a previous edit session, even if you haven't saved them.
- **Limited history**: Grafana keeps up to 100 changes in the history. When the limit is reached, the oldest changes are removed first.

## Panel layouts

Panel layouts control the size and arrangement of panels in the dashboard.
There are two panel layout options:

- **Custom**: You can position and size panels individually. This is the default selection for a new dashboard. **Show/hide rules** are not supported.
- **Auto grid**: Panels resize and fit automatically to create a uniform grid. You can't make manual changes to this layout. **Show/hide rules** are supported.

When you first create a dashboard, the default layout is **Auto**.
However, you can change this default in the dashboard settings.

### Auto grid layout

In the auto grid layout, panels are automatically sized and positioned as you add them.
There are default parameters to constrain the layout, and you can update these to have more control over the display:

| Option            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Min column width  | Choose from **Standard**, **Narrow**, **Wide**, or **Custom**, for which you can enter the minimum width in pixels.                                                                                                                                                                                                                                                                                                                                                                          |
| Max columns       | Set a number up to 10.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Row height        | Choose from **Standard**, **Short**, **Tall**, and **Custom**, for which you can enter the row height in pixels. The named sizes are the same as for **Row height**: **Short** is 168 pixels, **Standard** is 320 pixels, and **Tall** is 512 pixels.                                                                                                                                                                                                                                        |
| Fill screen       | <p>Toggle the switch on to have the panel fill the entire height of the screen. If the panel is in a row, the **Fill screen** toggle for the row must also be enabled (refer to [grouping configuration options](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/#grouping-configuration-options)).</p><p>When **Fill screen** is toggled on, the [Auto fit](#auto-fit-panels-to-content) option isn't available.</p> |
| Auto fit          | Toggle the switch on to size panels to their content instead of to a fixed row height. This option is available only when the **Fill screen** option is toggled off, and Grafana hides **Fill screen** when **Auto fit** is toggled on. For more information, refer to [Auto fit panels to content](#auto-fit-panels-to-content). (Public preview)                                                                                                                                           |
| Min height        | Only displayed when **Auto fit** is toggled on. The smallest height a panel can have. Choose from **None**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 2000. When you select **None**, a panel can shrink to the height of its content.                                                                                                                                                                                           |
| Max height        | Only displayed when **Auto fit** is toggled on. The largest height to which a panel can grow. Choose from **Unlimited**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 10000. The default is **Unlimited**.                                                                                                                                                                                                                          |
| Match row heights | Only displayed when **Auto fit** is toggled on. Controls how panels that share a row line up. This option is on by default, which stretches all panels in a row to the height of the tallest panel. Turn it off to have each panel keep its own height. Panels that don't auto fit maintain the row height.                                                                                                                                                                                  |

If you try to resize a panel in auto grid layout, a dialog box opens with the following options:

- **Edit auto layout**: Adjust the layout configuration.
- **Switch to custom layout**: Resize and position panels manually.

If you're working in a tab, the layout type indicator is automatically displayed. To see which layout type is active for a row, hover your cursor over that row to display the indicator.

![Dashboard showing auto layout indicators](https://grafana.com/media/docs/grafana/dashboards/screenshot-auto-layout-indicators-v13.3.2.png)

For repeated panels, this interaction is available on the last panel in the group.

#### Auto fit panels to content

> **Public preview**
>
> Auto fit is in public preview. Enable it with the `grafana.dashboardsAutoHeightPanels` feature toggle.

By default, the auto grid layout gives every panel the same fixed height, which you set with **Row height**.
With the **Auto fit** option enabled, each panel sets its height to match its content, within a minimum and maximum height range that you choose.
For example, when you lower the **Min height** selection, a short text panel doesn't leave empty space.
Alternatively, when you set the **Max height** to **Unlimited**, a long table can show all of its rows without an inner scroll bar.

Auto fit only works with the table and text visualizations.
Other visualizations keep the row height, even when you turn on **Auto fit**.

##### Auto fit behavior

- **Unsupported panels**: Rows that include a panel that doesn't support auto fit are always at least as tall as the row height.
- **Shorter rows**: In rows where every panel auto fits, setting **Min height** lower than the row height makes the row shorter, so there's no empty space below short panels.
- **Content overflow**: If a panel's content is taller than the **Max height** setting, the panel stops growing. The panel header stays in place, and the content scrolls.
- **Pagination**: Panels that paginate their content work differently. For example, when you turn on **Enable pagination** in the options of a table panel with a max height, the panel shows as many rows per page as will fit.
  With **Max height** set to **Unlimited**, the panel grows to show all of its content, so there's no page height to fit.

##### Override auto fit for a panel

You can override the layout setting for individual table and text panels.
When you select a panel with one of these visualizations, the **Auto fit** section in the sidebar offers the following choices:

- **Default**: The panel follows the layout setting.
- **On**: The panel fits to its content, even when **Auto fit** is off for the layout.
- **Off**: The panel keeps the row height, even when **Auto fit** is on for the layout.

Repeated panels use the same setting as the panel they repeat.

### Update panel layout

To update the panel layout, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:
   - To update the dashboard layout, click the **Dashboard options** icon to open the sidebar.
   - To update the layout of a row or tab, hover your cursor over it and click **Row settings** or **Tab settings** in the actions tooltip to open the sidebar.

4. Under **Layout**, select **Custom** or **Auto**.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Configure repeat options

You can configure Grafana to dynamically add panels, rows, or tabs to a dashboard based on the value of a variable.
Variables dynamically change your queries across all panels, rows, or tabs in a dashboard.

This only applies to queries that include a multi-value variable.

To configure repeats, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Repeat options** section.

5. Select the **Repeat by variable**.

6. For panels in a custom layout, set the following options:
   1. Under **Repeat direction**, choose one of the following:
      - **Horizontal** - Arrange panels side-by-side. Grafana adjusts the width of a repeated panel. You can’t mix other panels on a row with a repeated panel.
      - **Vertical** - Arrange panels in a column. The width of repeated panels is the same as the original, repeated panel.
   2. If you selected **Horizontal**, select a value in the **Max per row** drop-down list to control the maximum number of panels that can be in a row.

7. (Optional) To provide context to dashboard users, add the variable name to the panel, row, or tab title.

8. When you've finished setting the repeat option, click **Save**.

9. (Optional) Enter a description of the changes you've made.

10. Click **Save**.

11. Select **Viewing** in the dashboard mode drop-down list.

### Repeating rows and tabs and the Dashboard special data source

If a row includes panels using the special [Dashboard data source](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources)—the data source that uses a result set from another panel in the same dashboard—then corresponding panels in repeated rows will reference the panel in the original row, not the ones in the repeated rows.
The same behavior applies to tabs.

For example, in a dashboard:

- `Row 1` includes `Panel 1A` and `Panel 1B`
- `Panel 1B` uses the results from `Panel 1A` by way of the `-- Dashboard --` data source
- Repeating row, `Row 2`, includes `Panel 2A` and `Panel 2B`
- `Panel 2B` references `Panel 1A`, not `Panel 2A`

## Show/hide rules

You can configure panels, rows, and tabs to be shown or hidden based on rules.
For example, you can set a panel to be hidden if there's no data returned by a query or a tab to only be shown if a specific variable value is present.

There are three types of show/hide rules to choose from:

- [Query result](#query-result-rule)
- [Template variable](#template-variable-rule)
- [Time range less than](#time-range-less-than-rule)

For steps to create show/hide rules, refer to [Configure show/hide rules](#configure-showhide-rules).

> **Note**
>
> You can only configure show/hide rules for panels in the **Auto grid** layout. Set the panel layout at the dashboard, row, or tab-level.

### Query result rule

Show or hide a panel based on whether or not the query returns any results.
The rule provides **Has data** and **No data** options, so you can choose to show or hide the panel based on the presence or absence of data.

For example, if you have a dashboard with several panels and only want panels that return data to appear, set the rule as follows:

- Panel visibility > Show
- Query result > Has data

Alternatively, you might also want to troubleshoot a dashboard with several panels to see which ones contain broken queries that aren't returning any results.
In this case, you'd set the rule as follows:

- Panel visibility > Show
- Query result > No data

### Template variable rule

Show or hide a panel, row, or tab dynamically based on a variable value.
You can select any variable that's configured for the dashboard and choose from the following operators for maximum flexibility:

- Equals
- Not equals
- Matches (regular expression values)
- Not matches (regular expression values)

You can [add more variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables) if you need to without leaving the dashboard.

### Time range less than rule

Show or hide a panel, row, or tab if the dashboard time range is shorter than the selected time range.
This ensures that as you change the time range of the dashboard, you only see data relevant to that time period.

For example, a dashboard that's tracking adoption of a feature over time has the following setup:

- Dashboard time range is **Last 7 days**
- One panel tracks weekly stats
- One panel tracks daily stats

For the panel tracking weekly stats, a rule is set up to hide it if the dashboard time range is less than 7 days.
For the panel tracking daily stats, a rule is set up to hide it if the dashboard time range is less 24 hours.
This configuration ensures that these time-based panels are only displayed when enough time has passed to make them relevant.

For this rule type, you can select time ranges from **5 minutes** to **5 years**.

### Configure show/hide rules

To configure a show/hide rule, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Show / hide rules** section.

5. Select **Show** or **Hide** to set whether the panel, row, or tab is shown or hidden based on the rules outcome.

6. Click **+ Add rule**.

7. Select a rule type:
   - **Query result**: Show or hide a panel based on query results. Choose from **Has data** and **No data**.
   - **Template variable**: Show or hide the panel, row, or tab dynamically based on the variable value. Select a variable and operator, and enter a value.
   - **Time range less than**: Show or hide the panel, row, or tab if the dashboard time range is shorter than the selected time range. Select a time range from **5 minutes** to **5 years**.

8. If you've configured multiple rules, the **Match rules** option displays. Select one of the following:
   - **Match all**: The panel, row, or tab is shown or hidden only if *all* the rules are matched.
   - **Match any**: The panel, row, or tab is shown or hidden if *any* of the rules are matched.

9. When you've finished setting rules, save the dashboard.

10. (Optional) Enter a description of the changes you've made.

11. Click **Save**.

12. Select **Viewing** in the dashboard mode drop-down list.

Hidden panels, rows, or tabs aren't visible when the dashboard is in view mode.
In edit mode, hidden dashboard elements are displayed with an icon or overlay indicating this.

## Move a panel

To move a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to move.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click the panel title and drag the panel to another row or tab, or to a new position on the dashboard.

   If the panel doesn't have a title, hover your cursor over the panel to display the actions tooltip, and drag the panel by the drag handle in the tooltip.

   If the dashboard has groupings, you can only move the panel to another grouping.

5. When the new position is highlighted in a solid blue line, drop the panel.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save** again.

9. Select **Viewing** in the dashboard mode drop-down list.

## Resize a panel

When your dashboard or grouping has a **Custom** layout, you can manually resize a panel.

To resize a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to resize.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click and drag the lower-right corner of the panel to change the size of the panel.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Copy, duplicate, or delete dashboard elements

You can copy and paste, duplicate, or delete any dashboard element using the actions tooltip or the sidebar.
To delete several panels at once, you can also use the bulk actions tooltip; refer to [Group and delete multiple panels with bulk actions](#group-and-delete-multiple-panels-with-bulk-actions).

To manage dashboard elements, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, tab, or dashboard control you want to update to display the actions tooltip.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. In the actions tooltip, do one of the following:

   - To copy a panel, click the **More actions** menu icon and select **More > Copy**.
   - To copy a row or tab, click the **Copy to clipboard** icon.
   - To duplicate an element, click **Duplicate**. The duplicated element is added next to the original one. Proceed to step 6.
   - To delete an element, click **Remove** for a panel or **Delete** for any other element, and then confirm you want to delete it. Proceed to step 7. Grafana deletes a row or tab that doesn't contain any panels without asking for confirmation.

   Dashboard controls can't be copied.
   Alternatively, click the settings icon in the actions tooltip to open the sidebar, and then use the **Copy**, **Duplicate**, or **Delete** options at the top of the sidebar.

5. If you copied an element, navigate to the part of the dashboard where you want to add the copied element, and click **Paste panel**, **Paste row**, or **Paste tab**.

6. Update the copied or duplicated element if needed.

7. Click **Save**.

8. (Optional) Enter a description of the changes you've made.

9. Click **Save**.

10. Select **Viewing** in the dashboard mode drop-down list.

> **Note**
>
> For repeated instances of a row or tab, the **Copy to clipboard**, **Duplicate**, and **Delete** options are disabled in the actions tooltip, because you can't act on a repeated instance individually.
> Use these options on the original row or tab instead.

## Copy a dashboard

To make a copy of a dashboard, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Click the **Save** drop-down list and select **Save as copy**.

4. (Optional) Specify the name, folder, description, and whether or not to copy the original dashboard tags for the copied dashboard.

   By default, the copied dashboard has the same name as the original dashboard with the word "Copy" appended and is in the same folder.

5. Click **Save**.

You're now in the copied dashboard.

## Save a dashboard as a template

You can save a dashboard as a custom template, which gives you and your team a consistent starting point for new dashboards.
A custom template lets you apply your organization's preferred layout, panels, and settings.

For directions on how to do this, refer to the [Create custom dashboards templates](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#create-custom-dashboard-templates) documentation.

## Frequently asked questions

**How do I create a dashboard in Grafana?**

To create a dashboard, select New → New dashboard, then Add visualization.
Choose the data source you want to query, build your query, and pick a visualization type (time series, table, stat, and so on) to display the results.
Add as many panels as you need, then click Save dashboard to keep it.

**How do I add a panel to a dashboard?**

Open the dashboard in edit mode and click Add → Visualization.
Select a data source, write or build your query, choose how to visualize the results, and adjust the panel options on the right.
Click Apply to add the panel to the dashboard, then Save to persist your changes.

**Do I need to know my data source's query language?**

In most cases, yes.
Building effective dashboards requires understanding how to query your data source so you can retrieve the information you want to visualize.
Grafana provides visualization and editing tools, but the query syntax depends on the data source you're using.

1. To propagate changes to all panels, reload the dashboard.

You can stop a panel from repeating by selecting **Disable repeating** in the **Repeat by variable** drop-down list.

### Limitations of repeating panels

Panels generated by the repeat feature have the following limitations:

- **Generated panels can't be edited**: Only the source panel is editable and changes you make in the source panel editor apply to all generated copies.
- **Layout changes don't persist**: Each time the dashboard loads or refreshes, Grafana regenerates repeated panels from the source panel. Any layout changes you make to the generated copies are overwritten on reload.
- **You can't mix repeated panels**: You can't mix repeated panels with other panels on the same row when using the horizontal repeat direction.

If you need each panel to have a unique, stable layout position or individual settings, disable the repeat option and create separate panels manually instead.

## Show/hide rules

You can configure panels to be shown or hidden based on rules.
For example, you can set a panel to be hidden if there's no data returned by a query or to only be shown if a specific variable value is present.

# Create dashboards

Dashboards and panels allow you to show your data in visual form.
Each panel needs at least one query to display a visualization.

**Before you begin:**

- Ensure that you have the proper permissions. For more information about permissions, refer to [About users and permissions](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/).
- Understand the query language of the target data source.

> **Tip**
>
> The following directions guide you through building a dashboard from the empty state.
> You can also start from templates, including custom templates created by your organization, or suggestions.
> For more information, refer to [Create dashboards from templates and suggestions](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/).

## Create a dashboard

To create a dashboard, follow these steps:

1. Click **Dashboards** in the main menu.
2. Click **New** and select **New dashboard**.
3. Do one of the following:
   - Create a dashboard with Grafana Assistant by describing what you want to build. You can also [attach a template](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#start-from-an-empty-dashboard) for Assistant to adapt (public preview only). Make sure to save your dashboard.
   - Click **+ Add visualization**. Then proceed to the next step.

![Empty dashboard](https://grafana.com/media/docs/grafana/dashboards/screenshot-empty-dashboard-v13.4.png)

1. On the new panel, select one of the following options:

   - **Configure visualization**: Opens panel edit mode with the default data source for your instance preselected. Configure a query and set panel and visualization options.

   - **Use saved query**: Opens the **Saved queries** drawer. Select a query, and Grafana adds the panel with suggested visualization applied.

     Then, go to step 12.

   - **Use library panel**: Opens a drawer with a list of library panels. Select a library panel, and Grafana adds the panel.

     Then, go to step 12.

   > **Note**
   >
   > [Saved queries](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries) is only available on Grafana Enterprise and Grafana Cloud.

2. If you want to change the panel data source, in the **Queries** tab, click the **Data source** drop-down list and do one of the following:

   - Select one of your existing data sources.
   - Click **Open advanced data source picker** to select one of the Grafana [built-in special data sources](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources) or to configure a new data source (Admins only).

   For more information about data sources, refer to [Data sources](https://grafana.com/docs/grafana/v13.4/datasources/) for specific guidelines.

3. To create a query, do one of the following:
   - Write or construct a query in the query language of your data source.
   - Open the **Saved queries** drop-down menu and click **Replace query** to reuse a [saved query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries).

4. (Optional) To [save the query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#save-a-query) for reuse, click the **Saved queries** drop-down menu and select **Save query**.

5. Click **Refresh** to query the data source.

6. Select a suggested visualization or click **All visualizations** and select one from the full list.

![Visualization selector](https://grafana.com/media/docs/grafana/panels-visualizations/screenshot-viz-suggestions-v13.2.png)

Grafana displays a preview of your query results with the visualization applied.

For more information about configuring individual visualizations, refer to [Visualizations options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/).

1. (Optional) If the panel supports it, choose an option from the **Panel styles** section in the panel editor sidebar. Each style shows a live preview of how it changes the visualization. Clicking a style applies it to the panel.

   For more information about Panel styles, refer to the [Panel editor documentation](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-editor-overview/#panel-styles).

2. Refer to the following documentation for ways you can adjust panel settings.

   While not required, most visualizations need some adjustment before they properly display the information that you need.

   - [Configure standard options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-standard-options/)
   - [Visualization-specific options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/)
   - [Configure value mappings](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-value-mappings/)
   - [Configure thresholds](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-thresholds/)
   - [Override field values](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-overrides/)

3. Enter a title and description for the panel or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

4. Click **Save**.

5. Enter a title and description for the dashboard or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

6. Select a folder, if applicable.

7. Click **Save**

8. Click **Back**.

9. Select **Viewing** in the dashboard mode drop-down list.

## Dashboard edit

Now that you've created a basic dashboard, you can augment it with more options, which is explained in the following sections:

- [The sidebar and toolbar](#the-sidebar-and-toolbar): Learn about editing without leaving the dashboard.
- [Navigate using the content outline](#navigate-using-the-content-outline): Learn how to quickly navigate to any dashboard element with the content outline.
- [Edit a dashboard](#edit-a-dashboard): Learn how to edit a dashboard.
- [Undo and redo changes](#undo-and-redo-changes): Learn how to revert and reinstate changes while you edit.

### The sidebar and toolbar

The *sidebar* allows you to make changes without leaving the dashboard, by displaying options associated with the part of the dashboard that's in focus.

The *toolbar* is next to the sidebar, and it includes options that are useful to have available all the time.

The following image shows the parts of the sidebar and the toolbar.
Hover your cursor over the numbers to display descriptions of the toolbar options (descriptions also follow the image):

![An annotated image of the sidebar and toolbar](https://grafana.com/media/docs/grafana/dashboards/screenshot-edit-mode-imagemap-v13.3.2.png)

**Add new element**: Click to open the sidebar with add options. Click again to close. Edit mode only.

**Dashboard options**: Click the icon to open the sidebar and access dashboard options. Click again to close. Edit mode only.

**Feedback**: Submit feedback on the new editing experience. Edit mode only.

**Edit as code**: Edit the dashboard JSON. Click again to close. Edit mode only.

**Export**: Click to display [export](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/share-dashboards-panels/#export-dashboards) options.

**Content outline**: Navigate a dashboard using the [Content outline](#navigate-using-the-content-outline).

**Filters overview**: Open the filters overview drawer.

**Dashboard insights**: View [dashboard analytics](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/assess-dashboard-usage/) including information about users, activity, and query counts.

**Hide**: Click to hide the sidebar and toolbar.

The toolbar is displayed in both edit and view mode, but the **Dashboard options**, **Feedback**, and **Edit as code** icons aren't available in view mode.

The available configuration options in the sidebar differ depending on the selected dashboard element:

- **Dashboards**: High-level options are in the sidebar and further configuration options are in the **Settings** page.
- **Groupings (rows and tabs)**: All configuration options are available in the sidebar.
- **Panels**: High-level options are in the sidebar and further configuration options are in the **Edit panel** view.

#### Open the sidebar for an element

In edit mode, open the sidebar for an element or dashboard control by hovering over it to display the actions tooltip, and then click the element's settings icon.

This applies to:

- Panels
- Rows and tabs (groupings)
- Dashboard controls: filters, variables, annotations, and links

The actions tooltip is also displayed when keyboard focus moves onto the element.
Press `Tab` to move into the tooltip actions and `Escape` to close it.

You can also open the sidebar in the following ways, independent of an element:

- **Dashboard options icon**: Click the **Dashboard options** icon in the toolbar to open the sidebar with the dashboard options.
- **Adding a dashboard element**: When you add any dashboard element, the sidebar opens with the configuration options for the new element.
- **Edit auto layout**: When you try to resize a panel in an auto grid layout, click **Edit auto layout** to open the layout options in the sidebar.

When the sidebar is already open, selecting another element updates the sidebar to show that element's options.

#### Docked and undocked sidebar

You can choose to use the sidebar docked or undocked by clicking the **Dock/Undock** icon in the sidebar.
When the sidebar is docked, the content of the dashboard resizes to accommodate the sidebar.
When it's undocked, the sidebar floats on top of the dashboard content.
In edit mode, the sidebar is docked by default and in view mode, it's undocked.

> **Note**
>
> On mobile devices, the sidebar is docked by default in edit mode.

The following table describes how the sidebar behaves when docked or undocked in *edit mode*:

| Docked                                                                      | Undocked                                                                                   |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| After the sidebar is open, it remains open regardless of where you click.   | The sidebar closes if you don't select a dashboard element.                                |
| The sidebar displays dashboard options when you click the dashboard canvas. | The sidebar only displays dashboard options when you click the **Dashboard options** icon. |

When you dock or undock the sidebar, your choice is persisted for all dashboards you use in that Grafana instance, across sessions, by way of your browser's local storage.
You can clear this selection by clearing the following keys in your local storage:

- For view mode: `grafana.ui.sidebar.dashboard-view.docked`
- For edit mode: `grafana.ui.sidebar.dashboard.docked`

You can also resize both the sidebar and toolbar.
You can only resize the toolbar when the sidebar is closed and not docked, however, you can do so in view or edit mode.
Your resizing changes persist until you change them.

### Navigate using the content outline

The **Content outline** provides a tree-like structure that shows you all the parts of the dashboard and their relationships to each other, including panels, rows, tabs, and variables.
The outline also lets you quickly navigate the dashboard and is available in both view and edit modes (note that variables are only included in edit mode).

![Dashboard with outline open](https://grafana.com/media/docs/grafana/dashboards/screenshot-content-outline-v13.3.2.png)

To navigate the dashboard using the outline, follow these steps:

1. Navigate to the dashboard you want to view or update.

2. In the right toolbar, click the **Content outline** icon to open it.

3. Do one of the following:
   - Expand the outline to find the part of the dashboard you want to view or update.
   - Enter the name of the element in the outline search bar.

4. Click the tree item to navigate that part of the dashboard.

### Edit a dashboard

When you're editing a dashboard, clicking an element selects it and clicking it again clears the selection.
To open the sidebar for the element, hover over it and select the element's settings icon.

To edit a dashboard, follow these steps:

> **Note**
>
> Editing a dashboard, including building one with Grafana Assistant, isn't available on small screens

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:

   | Update                  | Action                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
   | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | Edit dashboard settings | Click the **Dashboard options** icon to access dashboard settings in the sidebar.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
   | Add more panels         | <p>Click the **Add new element** icon and select **Panel**.</p><p>You can also hover your cursor on the dashboard to display the **Add panel** button. This is helpful if you want to ensure that you add a new panel within a grouping.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
   | Add dashboard controls  | Click **Add new element** and select one of the following: <ul><li>[Filter and Group by](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-filters-and-group-by-controls)</li><li>[Variable](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables)</li><li>[Annotation query](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-annotation-queries)</li><li>[Link](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-links)</li></ul> |
   | Group panels            | Group panels in any of the following ways depending on your needs:<ul><li>Click the **Add new element** icon and select **Add row/Group into rows** or **Add tab/Group into tabs**.</li><li>Hover your cursor on the dashboard to display the **Group panels** button and select a grouping option.</li><li>Hold `Shift` and click the panels you want to group, and then select a grouping option from the sidebar or [the bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions).</li></ul><p>For more information on groupings, refer to [Panel groupings](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/).</p>                                  |
   | Edit panels             | <p>Hover your cursor over any part of a panel to display the [actions tooltip](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-overview/#actions-tooltip), which has the following options: **Edit visualization**, **Panel settings**, **Duplicate**, **Remove**, **Expand**, and **More actions**.</p><p>Click the **Edit visualization** icon to open the panel editor, or the **Panel settings** icon to access high-level panel options in the sidebar. To copy the panel, click the **More actions** menu icon and select **More > Copy**.</p>                                                                                                                                                           |
   | Delete multiple panels  | Hold `Shift` and click the panels you want to update, hover your cursor over one of them to display the [bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions), and then click **Delete**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
   | Edit dashboard controls | <p>Hover your cursor over any part of a dashboard control to display the actions tooltip, which has the following options: a settings icon, such as **Variable settings** or **Filter settings**, **Duplicate**, and **Delete**. Click the settings icon to access options in the sidebar. For some controls, the tooltip also includes an **Edit query** or **Edit values** option.                                                                                                                                                                                                                                                                                                                                                             |
   | Edit rows and tabs      | <p>Hover your cursor over any part of a row header or a tab to display the actions tooltip, which has the following options: **Row settings** or **Tab settings**, **Copy to clipboard**, **Duplicate**, and **Delete**.</p><p>Click **Row settings** or **Tab settings** to access grouping settings in the sidebar.</p>                                                                                                                                                                                                                                                                                                                                                                                                                        |
   | Change layouts          | Hover your cursor over a row or tab and click **Row settings** or **Tab settings**, or click the **Dashboard options** icon, to open the sidebar and access layout options. For more information, refer to [panel layout options](#panel-layouts).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
   | Undo or redo changes    | Click the **Undo** or **Redo** icon at the top of the dashboard, next to the **Save** button. For more information, refer to [Undo and redo changes](#undo-and-redo-changes).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

4. When you've finished making changes, click **Save**.

5. (Optional) Enter a description of the changes you've made.

6. Click **Save**.

7. Click **Back**, if needed.

8. Select **Viewing** in the dashboard mode drop-down list.

### Group and delete multiple panels with bulk actions

When you select more than one panel, you can group or delete them all at once, with the bulk actions menu.
This lets you make these changes directly on the dashboard, without opening the sidebar.

To group or delete multiple panels, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hold `Shift` and click each panel you want to select.

   A dotted blue line surrounds the selected panels.

4. Hover your cursor over any of the selected panels to display the actions tooltip.

   The tooltip shows the number of panels selected, including their [repeated instances](#configure-repeat-options).
   If you select only one panel that repeats, the tooltip displays single-panel options, and not bulk actions.

5. Choose one of the following:
   - **Group into row**: Moves the selected panels into a new row.
   - **Group into tab**: Moves the selected panels into a new tab.
   - **Delete**: Deletes all the selected panels.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save**.

9. Select **Viewing** in the dashboard mode drop-down list.

If you hover over a panel that isn't part of your selection, the tooltip displays single-panel options instead.

When grouping isn't available for your selection, for example because the selected panels are in different rows, hover your cursor over one of the selected panels to display a tooltip explaining why.

### Undo and redo changes

While you're editing a dashboard, you can revert a change with the **Undo** option and reinstate it with **Redo**.
The **Undo** and **Redo** icons are at the top of the dashboard, next to the **Save** button:

- Click the **Undo** icon to revert the most recent change.
- Click the **Redo** icon to reinstate the change you most recently reverted.

Grafana keeps up to 100 changes in the undo and redo history.
That means you can continue clicking **Undo** to keep undoing changes you've made, or **Redo** to keep reinstating changes, even if you've saved the dashboard.
Hover your cursor over the icons to display a tooltip with the change you're about to revert or reinstate:

[Screen recording of three changes being reverted and one reinstated](https://grafana.com/media/docs/grafana/dashboards/screenrecord-undo-redo-stack-v13.4.mp4)

While the undo and redo options aren't available when you're in the panel editor, you can undo and redo those panel changes when you go back to the dashboard.
If you make multiple changes to the panel before returning to the dashboard, all the changes are reverted or reinstated as a batch.

Keep the following undo and redo behavior in mind:

- **Options disabled when there are no changes**: **Undo** is disabled until you make a change, and **Redo** is disabled until you undo a change.
- **History resets in a new session**: You can't undo changes from a previous edit session, even if you haven't saved them.
- **Limited history**: Grafana keeps up to 100 changes in the history. When the limit is reached, the oldest changes are removed first.

## Panel layouts

Panel layouts control the size and arrangement of panels in the dashboard.
There are two panel layout options:

- **Custom**: You can position and size panels individually. This is the default selection for a new dashboard. **Show/hide rules** are not supported.
- **Auto grid**: Panels resize and fit automatically to create a uniform grid. You can't make manual changes to this layout. **Show/hide rules** are supported.

When you first create a dashboard, the default layout is **Auto**.
However, you can change this default in the dashboard settings.

### Auto grid layout

In the auto grid layout, panels are automatically sized and positioned as you add them.
There are default parameters to constrain the layout, and you can update these to have more control over the display:

| Option            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Min column width  | Choose from **Standard**, **Narrow**, **Wide**, or **Custom**, for which you can enter the minimum width in pixels.                                                                                                                                                                                                                                                                                                                                                                          |
| Max columns       | Set a number up to 10.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Row height        | Choose from **Standard**, **Short**, **Tall**, and **Custom**, for which you can enter the row height in pixels. The named sizes are the same as for **Row height**: **Short** is 168 pixels, **Standard** is 320 pixels, and **Tall** is 512 pixels.                                                                                                                                                                                                                                        |
| Fill screen       | <p>Toggle the switch on to have the panel fill the entire height of the screen. If the panel is in a row, the **Fill screen** toggle for the row must also be enabled (refer to [grouping configuration options](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/#grouping-configuration-options)).</p><p>When **Fill screen** is toggled on, the [Auto fit](#auto-fit-panels-to-content) option isn't available.</p> |
| Auto fit          | Toggle the switch on to size panels to their content instead of to a fixed row height. This option is available only when the **Fill screen** option is toggled off, and Grafana hides **Fill screen** when **Auto fit** is toggled on. For more information, refer to [Auto fit panels to content](#auto-fit-panels-to-content). (Public preview)                                                                                                                                           |
| Min height        | Only displayed when **Auto fit** is toggled on. The smallest height a panel can have. Choose from **None**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 2000. When you select **None**, a panel can shrink to the height of its content.                                                                                                                                                                                           |
| Max height        | Only displayed when **Auto fit** is toggled on. The largest height to which a panel can grow. Choose from **Unlimited**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 10000. The default is **Unlimited**.                                                                                                                                                                                                                          |
| Match row heights | Only displayed when **Auto fit** is toggled on. Controls how panels that share a row line up. This option is on by default, which stretches all panels in a row to the height of the tallest panel. Turn it off to have each panel keep its own height. Panels that don't auto fit maintain the row height.                                                                                                                                                                                  |

If you try to resize a panel in auto grid layout, a dialog box opens with the following options:

- **Edit auto layout**: Adjust the layout configuration.
- **Switch to custom layout**: Resize and position panels manually.

If you're working in a tab, the layout type indicator is automatically displayed. To see which layout type is active for a row, hover your cursor over that row to display the indicator.

![Dashboard showing auto layout indicators](https://grafana.com/media/docs/grafana/dashboards/screenshot-auto-layout-indicators-v13.3.2.png)

For repeated panels, this interaction is available on the last panel in the group.

#### Auto fit panels to content

> **Public preview**
>
> Auto fit is in public preview. Enable it with the `grafana.dashboardsAutoHeightPanels` feature toggle.

By default, the auto grid layout gives every panel the same fixed height, which you set with **Row height**.
With the **Auto fit** option enabled, each panel sets its height to match its content, within a minimum and maximum height range that you choose.
For example, when you lower the **Min height** selection, a short text panel doesn't leave empty space.
Alternatively, when you set the **Max height** to **Unlimited**, a long table can show all of its rows without an inner scroll bar.

Auto fit only works with the table and text visualizations.
Other visualizations keep the row height, even when you turn on **Auto fit**.

##### Auto fit behavior

- **Unsupported panels**: Rows that include a panel that doesn't support auto fit are always at least as tall as the row height.
- **Shorter rows**: In rows where every panel auto fits, setting **Min height** lower than the row height makes the row shorter, so there's no empty space below short panels.
- **Content overflow**: If a panel's content is taller than the **Max height** setting, the panel stops growing. The panel header stays in place, and the content scrolls.
- **Pagination**: Panels that paginate their content work differently. For example, when you turn on **Enable pagination** in the options of a table panel with a max height, the panel shows as many rows per page as will fit.
  With **Max height** set to **Unlimited**, the panel grows to show all of its content, so there's no page height to fit.

##### Override auto fit for a panel

You can override the layout setting for individual table and text panels.
When you select a panel with one of these visualizations, the **Auto fit** section in the sidebar offers the following choices:

- **Default**: The panel follows the layout setting.
- **On**: The panel fits to its content, even when **Auto fit** is off for the layout.
- **Off**: The panel keeps the row height, even when **Auto fit** is on for the layout.

Repeated panels use the same setting as the panel they repeat.

### Update panel layout

To update the panel layout, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:
   - To update the dashboard layout, click the **Dashboard options** icon to open the sidebar.
   - To update the layout of a row or tab, hover your cursor over it and click **Row settings** or **Tab settings** in the actions tooltip to open the sidebar.

4. Under **Layout**, select **Custom** or **Auto**.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Configure repeat options

You can configure Grafana to dynamically add panels, rows, or tabs to a dashboard based on the value of a variable.
Variables dynamically change your queries across all panels, rows, or tabs in a dashboard.

This only applies to queries that include a multi-value variable.

To configure repeats, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Repeat options** section.

5. Select the **Repeat by variable**.

6. For panels in a custom layout, set the following options:
   1. Under **Repeat direction**, choose one of the following:
      - **Horizontal** - Arrange panels side-by-side. Grafana adjusts the width of a repeated panel. You can’t mix other panels on a row with a repeated panel.
      - **Vertical** - Arrange panels in a column. The width of repeated panels is the same as the original, repeated panel.
   2. If you selected **Horizontal**, select a value in the **Max per row** drop-down list to control the maximum number of panels that can be in a row.

7. (Optional) To provide context to dashboard users, add the variable name to the panel, row, or tab title.

8. When you've finished setting the repeat option, click **Save**.

9. (Optional) Enter a description of the changes you've made.

10. Click **Save**.

11. Select **Viewing** in the dashboard mode drop-down list.

### Repeating rows and tabs and the Dashboard special data source

If a row includes panels using the special [Dashboard data source](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources)—the data source that uses a result set from another panel in the same dashboard—then corresponding panels in repeated rows will reference the panel in the original row, not the ones in the repeated rows.
The same behavior applies to tabs.

For example, in a dashboard:

- `Row 1` includes `Panel 1A` and `Panel 1B`
- `Panel 1B` uses the results from `Panel 1A` by way of the `-- Dashboard --` data source
- Repeating row, `Row 2`, includes `Panel 2A` and `Panel 2B`
- `Panel 2B` references `Panel 1A`, not `Panel 2A`

## Show/hide rules

You can configure panels, rows, and tabs to be shown or hidden based on rules.
For example, you can set a panel to be hidden if there's no data returned by a query or a tab to only be shown if a specific variable value is present.

There are three types of show/hide rules to choose from:

- [Query result](#query-result-rule)
- [Template variable](#template-variable-rule)
- [Time range less than](#time-range-less-than-rule)

For steps to create show/hide rules, refer to [Configure show/hide rules](#configure-showhide-rules).

> **Note**
>
> You can only configure show/hide rules for panels in the **Auto grid** layout. Set the panel layout at the dashboard, row, or tab-level.

### Query result rule

Show or hide a panel based on whether or not the query returns any results.
The rule provides **Has data** and **No data** options, so you can choose to show or hide the panel based on the presence or absence of data.

For example, if you have a dashboard with several panels and only want panels that return data to appear, set the rule as follows:

- Panel visibility > Show
- Query result > Has data

Alternatively, you might also want to troubleshoot a dashboard with several panels to see which ones contain broken queries that aren't returning any results.
In this case, you'd set the rule as follows:

- Panel visibility > Show
- Query result > No data

### Template variable rule

Show or hide a panel, row, or tab dynamically based on a variable value.
You can select any variable that's configured for the dashboard and choose from the following operators for maximum flexibility:

- Equals
- Not equals
- Matches (regular expression values)
- Not matches (regular expression values)

You can [add more variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables) if you need to without leaving the dashboard.

### Time range less than rule

Show or hide a panel, row, or tab if the dashboard time range is shorter than the selected time range.
This ensures that as you change the time range of the dashboard, you only see data relevant to that time period.

For example, a dashboard that's tracking adoption of a feature over time has the following setup:

- Dashboard time range is **Last 7 days**
- One panel tracks weekly stats
- One panel tracks daily stats

For the panel tracking weekly stats, a rule is set up to hide it if the dashboard time range is less than 7 days.
For the panel tracking daily stats, a rule is set up to hide it if the dashboard time range is less 24 hours.
This configuration ensures that these time-based panels are only displayed when enough time has passed to make them relevant.

For this rule type, you can select time ranges from **5 minutes** to **5 years**.

### Configure show/hide rules

To configure a show/hide rule, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Show / hide rules** section.

5. Select **Show** or **Hide** to set whether the panel, row, or tab is shown or hidden based on the rules outcome.

6. Click **+ Add rule**.

7. Select a rule type:
   - **Query result**: Show or hide a panel based on query results. Choose from **Has data** and **No data**.
   - **Template variable**: Show or hide the panel, row, or tab dynamically based on the variable value. Select a variable and operator, and enter a value.
   - **Time range less than**: Show or hide the panel, row, or tab if the dashboard time range is shorter than the selected time range. Select a time range from **5 minutes** to **5 years**.

8. If you've configured multiple rules, the **Match rules** option displays. Select one of the following:
   - **Match all**: The panel, row, or tab is shown or hidden only if *all* the rules are matched.
   - **Match any**: The panel, row, or tab is shown or hidden if *any* of the rules are matched.

9. When you've finished setting rules, save the dashboard.

10. (Optional) Enter a description of the changes you've made.

11. Click **Save**.

12. Select **Viewing** in the dashboard mode drop-down list.

Hidden panels, rows, or tabs aren't visible when the dashboard is in view mode.
In edit mode, hidden dashboard elements are displayed with an icon or overlay indicating this.

## Move a panel

To move a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to move.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click the panel title and drag the panel to another row or tab, or to a new position on the dashboard.

   If the panel doesn't have a title, hover your cursor over the panel to display the actions tooltip, and drag the panel by the drag handle in the tooltip.

   If the dashboard has groupings, you can only move the panel to another grouping.

5. When the new position is highlighted in a solid blue line, drop the panel.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save** again.

9. Select **Viewing** in the dashboard mode drop-down list.

## Resize a panel

When your dashboard or grouping has a **Custom** layout, you can manually resize a panel.

To resize a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to resize.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click and drag the lower-right corner of the panel to change the size of the panel.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Copy, duplicate, or delete dashboard elements

You can copy and paste, duplicate, or delete any dashboard element using the actions tooltip or the sidebar.
To delete several panels at once, you can also use the bulk actions tooltip; refer to [Group and delete multiple panels with bulk actions](#group-and-delete-multiple-panels-with-bulk-actions).

To manage dashboard elements, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, tab, or dashboard control you want to update to display the actions tooltip.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. In the actions tooltip, do one of the following:

   - To copy a panel, click the **More actions** menu icon and select **More > Copy**.
   - To copy a row or tab, click the **Copy to clipboard** icon.
   - To duplicate an element, click **Duplicate**. The duplicated element is added next to the original one. Proceed to step 6.
   - To delete an element, click **Remove** for a panel or **Delete** for any other element, and then confirm you want to delete it. Proceed to step 7. Grafana deletes a row or tab that doesn't contain any panels without asking for confirmation.

   Dashboard controls can't be copied.
   Alternatively, click the settings icon in the actions tooltip to open the sidebar, and then use the **Copy**, **Duplicate**, or **Delete** options at the top of the sidebar.

5. If you copied an element, navigate to the part of the dashboard where you want to add the copied element, and click **Paste panel**, **Paste row**, or **Paste tab**.

6. Update the copied or duplicated element if needed.

7. Click **Save**.

8. (Optional) Enter a description of the changes you've made.

9. Click **Save**.

10. Select **Viewing** in the dashboard mode drop-down list.

> **Note**
>
> For repeated instances of a row or tab, the **Copy to clipboard**, **Duplicate**, and **Delete** options are disabled in the actions tooltip, because you can't act on a repeated instance individually.
> Use these options on the original row or tab instead.

## Copy a dashboard

To make a copy of a dashboard, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Click the **Save** drop-down list and select **Save as copy**.

4. (Optional) Specify the name, folder, description, and whether or not to copy the original dashboard tags for the copied dashboard.

   By default, the copied dashboard has the same name as the original dashboard with the word "Copy" appended and is in the same folder.

5. Click **Save**.

You're now in the copied dashboard.

## Save a dashboard as a template

You can save a dashboard as a custom template, which gives you and your team a consistent starting point for new dashboards.
A custom template lets you apply your organization's preferred layout, panels, and settings.

For directions on how to do this, refer to the [Create custom dashboards templates](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#create-custom-dashboard-templates) documentation.

## Frequently asked questions

**How do I create a dashboard in Grafana?**

To create a dashboard, select New → New dashboard, then Add visualization.
Choose the data source you want to query, build your query, and pick a visualization type (time series, table, stat, and so on) to display the results.
Add as many panels as you need, then click Save dashboard to keep it.

**How do I add a panel to a dashboard?**

Open the dashboard in edit mode and click Add → Visualization.
Select a data source, write or build your query, choose how to visualize the results, and adjust the panel options on the right.
Click Apply to add the panel to the dashboard, then Save to persist your changes.

**Do I need to know my data source's query language?**

In most cases, yes.
Building effective dashboards requires understanding how to query your data source so you can retrieve the information you want to visualize.
Grafana provides visualization and editing tools, but the query syntax depends on the data source you're using.

### Query result rule

# Create dashboards

Dashboards and panels allow you to show your data in visual form.
Each panel needs at least one query to display a visualization.

**Before you begin:**

- Ensure that you have the proper permissions. For more information about permissions, refer to [About users and permissions](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/).
- Understand the query language of the target data source.

> **Tip**
>
> The following directions guide you through building a dashboard from the empty state.
> You can also start from templates, including custom templates created by your organization, or suggestions.
> For more information, refer to [Create dashboards from templates and suggestions](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/).

## Create a dashboard

To create a dashboard, follow these steps:

1. Click **Dashboards** in the main menu.
2. Click **New** and select **New dashboard**.
3. Do one of the following:
   - Create a dashboard with Grafana Assistant by describing what you want to build. You can also [attach a template](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#start-from-an-empty-dashboard) for Assistant to adapt (public preview only). Make sure to save your dashboard.
   - Click **+ Add visualization**. Then proceed to the next step.

![Empty dashboard](https://grafana.com/media/docs/grafana/dashboards/screenshot-empty-dashboard-v13.4.png)

1. On the new panel, select one of the following options:

   - **Configure visualization**: Opens panel edit mode with the default data source for your instance preselected. Configure a query and set panel and visualization options.

   - **Use saved query**: Opens the **Saved queries** drawer. Select a query, and Grafana adds the panel with suggested visualization applied.

     Then, go to step 12.

   - **Use library panel**: Opens a drawer with a list of library panels. Select a library panel, and Grafana adds the panel.

     Then, go to step 12.

   > **Note**
   >
   > [Saved queries](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries) is only available on Grafana Enterprise and Grafana Cloud.

2. If you want to change the panel data source, in the **Queries** tab, click the **Data source** drop-down list and do one of the following:

   - Select one of your existing data sources.
   - Click **Open advanced data source picker** to select one of the Grafana [built-in special data sources](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources) or to configure a new data source (Admins only).

   For more information about data sources, refer to [Data sources](https://grafana.com/docs/grafana/v13.4/datasources/) for specific guidelines.

3. To create a query, do one of the following:
   - Write or construct a query in the query language of your data source.
   - Open the **Saved queries** drop-down menu and click **Replace query** to reuse a [saved query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries).

4. (Optional) To [save the query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#save-a-query) for reuse, click the **Saved queries** drop-down menu and select **Save query**.

5. Click **Refresh** to query the data source.

6. Select a suggested visualization or click **All visualizations** and select one from the full list.

![Visualization selector](https://grafana.com/media/docs/grafana/panels-visualizations/screenshot-viz-suggestions-v13.2.png)

Grafana displays a preview of your query results with the visualization applied.

For more information about configuring individual visualizations, refer to [Visualizations options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/).

1. (Optional) If the panel supports it, choose an option from the **Panel styles** section in the panel editor sidebar. Each style shows a live preview of how it changes the visualization. Clicking a style applies it to the panel.

   For more information about Panel styles, refer to the [Panel editor documentation](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-editor-overview/#panel-styles).

2. Refer to the following documentation for ways you can adjust panel settings.

   While not required, most visualizations need some adjustment before they properly display the information that you need.

   - [Configure standard options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-standard-options/)
   - [Visualization-specific options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/)
   - [Configure value mappings](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-value-mappings/)
   - [Configure thresholds](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-thresholds/)
   - [Override field values](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-overrides/)

3. Enter a title and description for the panel or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

4. Click **Save**.

5. Enter a title and description for the dashboard or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

6. Select a folder, if applicable.

7. Click **Save**

8. Click **Back**.

9. Select **Viewing** in the dashboard mode drop-down list.

## Dashboard edit

Now that you've created a basic dashboard, you can augment it with more options, which is explained in the following sections:

- [The sidebar and toolbar](#the-sidebar-and-toolbar): Learn about editing without leaving the dashboard.
- [Navigate using the content outline](#navigate-using-the-content-outline): Learn how to quickly navigate to any dashboard element with the content outline.
- [Edit a dashboard](#edit-a-dashboard): Learn how to edit a dashboard.
- [Undo and redo changes](#undo-and-redo-changes): Learn how to revert and reinstate changes while you edit.

### The sidebar and toolbar

The *sidebar* allows you to make changes without leaving the dashboard, by displaying options associated with the part of the dashboard that's in focus.

The *toolbar* is next to the sidebar, and it includes options that are useful to have available all the time.

The following image shows the parts of the sidebar and the toolbar.
Hover your cursor over the numbers to display descriptions of the toolbar options (descriptions also follow the image):

![An annotated image of the sidebar and toolbar](https://grafana.com/media/docs/grafana/dashboards/screenshot-edit-mode-imagemap-v13.3.2.png)

**Add new element**: Click to open the sidebar with add options. Click again to close. Edit mode only.

**Dashboard options**: Click the icon to open the sidebar and access dashboard options. Click again to close. Edit mode only.

**Feedback**: Submit feedback on the new editing experience. Edit mode only.

**Edit as code**: Edit the dashboard JSON. Click again to close. Edit mode only.

**Export**: Click to display [export](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/share-dashboards-panels/#export-dashboards) options.

**Content outline**: Navigate a dashboard using the [Content outline](#navigate-using-the-content-outline).

**Filters overview**: Open the filters overview drawer.

**Dashboard insights**: View [dashboard analytics](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/assess-dashboard-usage/) including information about users, activity, and query counts.

**Hide**: Click to hide the sidebar and toolbar.

The toolbar is displayed in both edit and view mode, but the **Dashboard options**, **Feedback**, and **Edit as code** icons aren't available in view mode.

The available configuration options in the sidebar differ depending on the selected dashboard element:

- **Dashboards**: High-level options are in the sidebar and further configuration options are in the **Settings** page.
- **Groupings (rows and tabs)**: All configuration options are available in the sidebar.
- **Panels**: High-level options are in the sidebar and further configuration options are in the **Edit panel** view.

#### Open the sidebar for an element

In edit mode, open the sidebar for an element or dashboard control by hovering over it to display the actions tooltip, and then click the element's settings icon.

This applies to:

- Panels
- Rows and tabs (groupings)
- Dashboard controls: filters, variables, annotations, and links

The actions tooltip is also displayed when keyboard focus moves onto the element.
Press `Tab` to move into the tooltip actions and `Escape` to close it.

You can also open the sidebar in the following ways, independent of an element:

- **Dashboard options icon**: Click the **Dashboard options** icon in the toolbar to open the sidebar with the dashboard options.
- **Adding a dashboard element**: When you add any dashboard element, the sidebar opens with the configuration options for the new element.
- **Edit auto layout**: When you try to resize a panel in an auto grid layout, click **Edit auto layout** to open the layout options in the sidebar.

When the sidebar is already open, selecting another element updates the sidebar to show that element's options.

#### Docked and undocked sidebar

You can choose to use the sidebar docked or undocked by clicking the **Dock/Undock** icon in the sidebar.
When the sidebar is docked, the content of the dashboard resizes to accommodate the sidebar.
When it's undocked, the sidebar floats on top of the dashboard content.
In edit mode, the sidebar is docked by default and in view mode, it's undocked.

> **Note**
>
> On mobile devices, the sidebar is docked by default in edit mode.

The following table describes how the sidebar behaves when docked or undocked in *edit mode*:

| Docked                                                                      | Undocked                                                                                   |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| After the sidebar is open, it remains open regardless of where you click.   | The sidebar closes if you don't select a dashboard element.                                |
| The sidebar displays dashboard options when you click the dashboard canvas. | The sidebar only displays dashboard options when you click the **Dashboard options** icon. |

When you dock or undock the sidebar, your choice is persisted for all dashboards you use in that Grafana instance, across sessions, by way of your browser's local storage.
You can clear this selection by clearing the following keys in your local storage:

- For view mode: `grafana.ui.sidebar.dashboard-view.docked`
- For edit mode: `grafana.ui.sidebar.dashboard.docked`

You can also resize both the sidebar and toolbar.
You can only resize the toolbar when the sidebar is closed and not docked, however, you can do so in view or edit mode.
Your resizing changes persist until you change them.

### Navigate using the content outline

The **Content outline** provides a tree-like structure that shows you all the parts of the dashboard and their relationships to each other, including panels, rows, tabs, and variables.
The outline also lets you quickly navigate the dashboard and is available in both view and edit modes (note that variables are only included in edit mode).

![Dashboard with outline open](https://grafana.com/media/docs/grafana/dashboards/screenshot-content-outline-v13.3.2.png)

To navigate the dashboard using the outline, follow these steps:

1. Navigate to the dashboard you want to view or update.

2. In the right toolbar, click the **Content outline** icon to open it.

3. Do one of the following:
   - Expand the outline to find the part of the dashboard you want to view or update.
   - Enter the name of the element in the outline search bar.

4. Click the tree item to navigate that part of the dashboard.

### Edit a dashboard

When you're editing a dashboard, clicking an element selects it and clicking it again clears the selection.
To open the sidebar for the element, hover over it and select the element's settings icon.

To edit a dashboard, follow these steps:

> **Note**
>
> Editing a dashboard, including building one with Grafana Assistant, isn't available on small screens

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:

   | Update                  | Action                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
   | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | Edit dashboard settings | Click the **Dashboard options** icon to access dashboard settings in the sidebar.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
   | Add more panels         | <p>Click the **Add new element** icon and select **Panel**.</p><p>You can also hover your cursor on the dashboard to display the **Add panel** button. This is helpful if you want to ensure that you add a new panel within a grouping.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
   | Add dashboard controls  | Click **Add new element** and select one of the following: <ul><li>[Filter and Group by](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-filters-and-group-by-controls)</li><li>[Variable](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables)</li><li>[Annotation query](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-annotation-queries)</li><li>[Link](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-links)</li></ul> |
   | Group panels            | Group panels in any of the following ways depending on your needs:<ul><li>Click the **Add new element** icon and select **Add row/Group into rows** or **Add tab/Group into tabs**.</li><li>Hover your cursor on the dashboard to display the **Group panels** button and select a grouping option.</li><li>Hold `Shift` and click the panels you want to group, and then select a grouping option from the sidebar or [the bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions).</li></ul><p>For more information on groupings, refer to [Panel groupings](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/).</p>                                  |
   | Edit panels             | <p>Hover your cursor over any part of a panel to display the [actions tooltip](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-overview/#actions-tooltip), which has the following options: **Edit visualization**, **Panel settings**, **Duplicate**, **Remove**, **Expand**, and **More actions**.</p><p>Click the **Edit visualization** icon to open the panel editor, or the **Panel settings** icon to access high-level panel options in the sidebar. To copy the panel, click the **More actions** menu icon and select **More > Copy**.</p>                                                                                                                                                           |
   | Delete multiple panels  | Hold `Shift` and click the panels you want to update, hover your cursor over one of them to display the [bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions), and then click **Delete**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
   | Edit dashboard controls | <p>Hover your cursor over any part of a dashboard control to display the actions tooltip, which has the following options: a settings icon, such as **Variable settings** or **Filter settings**, **Duplicate**, and **Delete**. Click the settings icon to access options in the sidebar. For some controls, the tooltip also includes an **Edit query** or **Edit values** option.                                                                                                                                                                                                                                                                                                                                                             |
   | Edit rows and tabs      | <p>Hover your cursor over any part of a row header or a tab to display the actions tooltip, which has the following options: **Row settings** or **Tab settings**, **Copy to clipboard**, **Duplicate**, and **Delete**.</p><p>Click **Row settings** or **Tab settings** to access grouping settings in the sidebar.</p>                                                                                                                                                                                                                                                                                                                                                                                                                        |
   | Change layouts          | Hover your cursor over a row or tab and click **Row settings** or **Tab settings**, or click the **Dashboard options** icon, to open the sidebar and access layout options. For more information, refer to [panel layout options](#panel-layouts).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
   | Undo or redo changes    | Click the **Undo** or **Redo** icon at the top of the dashboard, next to the **Save** button. For more information, refer to [Undo and redo changes](#undo-and-redo-changes).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

4. When you've finished making changes, click **Save**.

5. (Optional) Enter a description of the changes you've made.

6. Click **Save**.

7. Click **Back**, if needed.

8. Select **Viewing** in the dashboard mode drop-down list.

### Group and delete multiple panels with bulk actions

When you select more than one panel, you can group or delete them all at once, with the bulk actions menu.
This lets you make these changes directly on the dashboard, without opening the sidebar.

To group or delete multiple panels, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hold `Shift` and click each panel you want to select.

   A dotted blue line surrounds the selected panels.

4. Hover your cursor over any of the selected panels to display the actions tooltip.

   The tooltip shows the number of panels selected, including their [repeated instances](#configure-repeat-options).
   If you select only one panel that repeats, the tooltip displays single-panel options, and not bulk actions.

5. Choose one of the following:
   - **Group into row**: Moves the selected panels into a new row.
   - **Group into tab**: Moves the selected panels into a new tab.
   - **Delete**: Deletes all the selected panels.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save**.

9. Select **Viewing** in the dashboard mode drop-down list.

If you hover over a panel that isn't part of your selection, the tooltip displays single-panel options instead.

When grouping isn't available for your selection, for example because the selected panels are in different rows, hover your cursor over one of the selected panels to display a tooltip explaining why.

### Undo and redo changes

While you're editing a dashboard, you can revert a change with the **Undo** option and reinstate it with **Redo**.
The **Undo** and **Redo** icons are at the top of the dashboard, next to the **Save** button:

- Click the **Undo** icon to revert the most recent change.
- Click the **Redo** icon to reinstate the change you most recently reverted.

Grafana keeps up to 100 changes in the undo and redo history.
That means you can continue clicking **Undo** to keep undoing changes you've made, or **Redo** to keep reinstating changes, even if you've saved the dashboard.
Hover your cursor over the icons to display a tooltip with the change you're about to revert or reinstate:

[Screen recording of three changes being reverted and one reinstated](https://grafana.com/media/docs/grafana/dashboards/screenrecord-undo-redo-stack-v13.4.mp4)

While the undo and redo options aren't available when you're in the panel editor, you can undo and redo those panel changes when you go back to the dashboard.
If you make multiple changes to the panel before returning to the dashboard, all the changes are reverted or reinstated as a batch.

Keep the following undo and redo behavior in mind:

- **Options disabled when there are no changes**: **Undo** is disabled until you make a change, and **Redo** is disabled until you undo a change.
- **History resets in a new session**: You can't undo changes from a previous edit session, even if you haven't saved them.
- **Limited history**: Grafana keeps up to 100 changes in the history. When the limit is reached, the oldest changes are removed first.

## Panel layouts

Panel layouts control the size and arrangement of panels in the dashboard.
There are two panel layout options:

- **Custom**: You can position and size panels individually. This is the default selection for a new dashboard. **Show/hide rules** are not supported.
- **Auto grid**: Panels resize and fit automatically to create a uniform grid. You can't make manual changes to this layout. **Show/hide rules** are supported.

When you first create a dashboard, the default layout is **Auto**.
However, you can change this default in the dashboard settings.

### Auto grid layout

In the auto grid layout, panels are automatically sized and positioned as you add them.
There are default parameters to constrain the layout, and you can update these to have more control over the display:

| Option            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Min column width  | Choose from **Standard**, **Narrow**, **Wide**, or **Custom**, for which you can enter the minimum width in pixels.                                                                                                                                                                                                                                                                                                                                                                          |
| Max columns       | Set a number up to 10.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Row height        | Choose from **Standard**, **Short**, **Tall**, and **Custom**, for which you can enter the row height in pixels. The named sizes are the same as for **Row height**: **Short** is 168 pixels, **Standard** is 320 pixels, and **Tall** is 512 pixels.                                                                                                                                                                                                                                        |
| Fill screen       | <p>Toggle the switch on to have the panel fill the entire height of the screen. If the panel is in a row, the **Fill screen** toggle for the row must also be enabled (refer to [grouping configuration options](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/#grouping-configuration-options)).</p><p>When **Fill screen** is toggled on, the [Auto fit](#auto-fit-panels-to-content) option isn't available.</p> |
| Auto fit          | Toggle the switch on to size panels to their content instead of to a fixed row height. This option is available only when the **Fill screen** option is toggled off, and Grafana hides **Fill screen** when **Auto fit** is toggled on. For more information, refer to [Auto fit panels to content](#auto-fit-panels-to-content). (Public preview)                                                                                                                                           |
| Min height        | Only displayed when **Auto fit** is toggled on. The smallest height a panel can have. Choose from **None**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 2000. When you select **None**, a panel can shrink to the height of its content.                                                                                                                                                                                           |
| Max height        | Only displayed when **Auto fit** is toggled on. The largest height to which a panel can grow. Choose from **Unlimited**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 10000. The default is **Unlimited**.                                                                                                                                                                                                                          |
| Match row heights | Only displayed when **Auto fit** is toggled on. Controls how panels that share a row line up. This option is on by default, which stretches all panels in a row to the height of the tallest panel. Turn it off to have each panel keep its own height. Panels that don't auto fit maintain the row height.                                                                                                                                                                                  |

If you try to resize a panel in auto grid layout, a dialog box opens with the following options:

- **Edit auto layout**: Adjust the layout configuration.
- **Switch to custom layout**: Resize and position panels manually.

If you're working in a tab, the layout type indicator is automatically displayed. To see which layout type is active for a row, hover your cursor over that row to display the indicator.

![Dashboard showing auto layout indicators](https://grafana.com/media/docs/grafana/dashboards/screenshot-auto-layout-indicators-v13.3.2.png)

For repeated panels, this interaction is available on the last panel in the group.

#### Auto fit panels to content

> **Public preview**
>
> Auto fit is in public preview. Enable it with the `grafana.dashboardsAutoHeightPanels` feature toggle.

By default, the auto grid layout gives every panel the same fixed height, which you set with **Row height**.
With the **Auto fit** option enabled, each panel sets its height to match its content, within a minimum and maximum height range that you choose.
For example, when you lower the **Min height** selection, a short text panel doesn't leave empty space.
Alternatively, when you set the **Max height** to **Unlimited**, a long table can show all of its rows without an inner scroll bar.

Auto fit only works with the table and text visualizations.
Other visualizations keep the row height, even when you turn on **Auto fit**.

##### Auto fit behavior

- **Unsupported panels**: Rows that include a panel that doesn't support auto fit are always at least as tall as the row height.
- **Shorter rows**: In rows where every panel auto fits, setting **Min height** lower than the row height makes the row shorter, so there's no empty space below short panels.
- **Content overflow**: If a panel's content is taller than the **Max height** setting, the panel stops growing. The panel header stays in place, and the content scrolls.
- **Pagination**: Panels that paginate their content work differently. For example, when you turn on **Enable pagination** in the options of a table panel with a max height, the panel shows as many rows per page as will fit.
  With **Max height** set to **Unlimited**, the panel grows to show all of its content, so there's no page height to fit.

##### Override auto fit for a panel

You can override the layout setting for individual table and text panels.
When you select a panel with one of these visualizations, the **Auto fit** section in the sidebar offers the following choices:

- **Default**: The panel follows the layout setting.
- **On**: The panel fits to its content, even when **Auto fit** is off for the layout.
- **Off**: The panel keeps the row height, even when **Auto fit** is on for the layout.

Repeated panels use the same setting as the panel they repeat.

### Update panel layout

To update the panel layout, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:
   - To update the dashboard layout, click the **Dashboard options** icon to open the sidebar.
   - To update the layout of a row or tab, hover your cursor over it and click **Row settings** or **Tab settings** in the actions tooltip to open the sidebar.

4. Under **Layout**, select **Custom** or **Auto**.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Configure repeat options

You can configure Grafana to dynamically add panels, rows, or tabs to a dashboard based on the value of a variable.
Variables dynamically change your queries across all panels, rows, or tabs in a dashboard.

This only applies to queries that include a multi-value variable.

To configure repeats, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Repeat options** section.

5. Select the **Repeat by variable**.

6. For panels in a custom layout, set the following options:
   1. Under **Repeat direction**, choose one of the following:
      - **Horizontal** - Arrange panels side-by-side. Grafana adjusts the width of a repeated panel. You can’t mix other panels on a row with a repeated panel.
      - **Vertical** - Arrange panels in a column. The width of repeated panels is the same as the original, repeated panel.
   2. If you selected **Horizontal**, select a value in the **Max per row** drop-down list to control the maximum number of panels that can be in a row.

7. (Optional) To provide context to dashboard users, add the variable name to the panel, row, or tab title.

8. When you've finished setting the repeat option, click **Save**.

9. (Optional) Enter a description of the changes you've made.

10. Click **Save**.

11. Select **Viewing** in the dashboard mode drop-down list.

### Repeating rows and tabs and the Dashboard special data source

If a row includes panels using the special [Dashboard data source](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources)—the data source that uses a result set from another panel in the same dashboard—then corresponding panels in repeated rows will reference the panel in the original row, not the ones in the repeated rows.
The same behavior applies to tabs.

For example, in a dashboard:

- `Row 1` includes `Panel 1A` and `Panel 1B`
- `Panel 1B` uses the results from `Panel 1A` by way of the `-- Dashboard --` data source
- Repeating row, `Row 2`, includes `Panel 2A` and `Panel 2B`
- `Panel 2B` references `Panel 1A`, not `Panel 2A`

## Show/hide rules

You can configure panels, rows, and tabs to be shown or hidden based on rules.
For example, you can set a panel to be hidden if there's no data returned by a query or a tab to only be shown if a specific variable value is present.

There are three types of show/hide rules to choose from:

- [Query result](#query-result-rule)
- [Template variable](#template-variable-rule)
- [Time range less than](#time-range-less-than-rule)

For steps to create show/hide rules, refer to [Configure show/hide rules](#configure-showhide-rules).

> **Note**
>
> You can only configure show/hide rules for panels in the **Auto grid** layout. Set the panel layout at the dashboard, row, or tab-level.

### Query result rule

Show or hide a panel based on whether or not the query returns any results.
The rule provides **Has data** and **No data** options, so you can choose to show or hide the panel based on the presence or absence of data.

For example, if you have a dashboard with several panels and only want panels that return data to appear, set the rule as follows:

- Panel visibility > Show
- Query result > Has data

Alternatively, you might also want to troubleshoot a dashboard with several panels to see which ones contain broken queries that aren't returning any results.
In this case, you'd set the rule as follows:

- Panel visibility > Show
- Query result > No data

### Template variable rule

Show or hide a panel, row, or tab dynamically based on a variable value.
You can select any variable that's configured for the dashboard and choose from the following operators for maximum flexibility:

- Equals
- Not equals
- Matches (regular expression values)
- Not matches (regular expression values)

You can [add more variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables) if you need to without leaving the dashboard.

### Time range less than rule

Show or hide a panel, row, or tab if the dashboard time range is shorter than the selected time range.
This ensures that as you change the time range of the dashboard, you only see data relevant to that time period.

For example, a dashboard that's tracking adoption of a feature over time has the following setup:

- Dashboard time range is **Last 7 days**
- One panel tracks weekly stats
- One panel tracks daily stats

For the panel tracking weekly stats, a rule is set up to hide it if the dashboard time range is less than 7 days.
For the panel tracking daily stats, a rule is set up to hide it if the dashboard time range is less 24 hours.
This configuration ensures that these time-based panels are only displayed when enough time has passed to make them relevant.

For this rule type, you can select time ranges from **5 minutes** to **5 years**.

### Configure show/hide rules

To configure a show/hide rule, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Show / hide rules** section.

5. Select **Show** or **Hide** to set whether the panel, row, or tab is shown or hidden based on the rules outcome.

6. Click **+ Add rule**.

7. Select a rule type:
   - **Query result**: Show or hide a panel based on query results. Choose from **Has data** and **No data**.
   - **Template variable**: Show or hide the panel, row, or tab dynamically based on the variable value. Select a variable and operator, and enter a value.
   - **Time range less than**: Show or hide the panel, row, or tab if the dashboard time range is shorter than the selected time range. Select a time range from **5 minutes** to **5 years**.

8. If you've configured multiple rules, the **Match rules** option displays. Select one of the following:
   - **Match all**: The panel, row, or tab is shown or hidden only if *all* the rules are matched.
   - **Match any**: The panel, row, or tab is shown or hidden if *any* of the rules are matched.

9. When you've finished setting rules, save the dashboard.

10. (Optional) Enter a description of the changes you've made.

11. Click **Save**.

12. Select **Viewing** in the dashboard mode drop-down list.

Hidden panels, rows, or tabs aren't visible when the dashboard is in view mode.
In edit mode, hidden dashboard elements are displayed with an icon or overlay indicating this.

## Move a panel

To move a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to move.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click the panel title and drag the panel to another row or tab, or to a new position on the dashboard.

   If the panel doesn't have a title, hover your cursor over the panel to display the actions tooltip, and drag the panel by the drag handle in the tooltip.

   If the dashboard has groupings, you can only move the panel to another grouping.

5. When the new position is highlighted in a solid blue line, drop the panel.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save** again.

9. Select **Viewing** in the dashboard mode drop-down list.

## Resize a panel

When your dashboard or grouping has a **Custom** layout, you can manually resize a panel.

To resize a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to resize.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click and drag the lower-right corner of the panel to change the size of the panel.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Copy, duplicate, or delete dashboard elements

You can copy and paste, duplicate, or delete any dashboard element using the actions tooltip or the sidebar.
To delete several panels at once, you can also use the bulk actions tooltip; refer to [Group and delete multiple panels with bulk actions](#group-and-delete-multiple-panels-with-bulk-actions).

To manage dashboard elements, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, tab, or dashboard control you want to update to display the actions tooltip.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. In the actions tooltip, do one of the following:

   - To copy a panel, click the **More actions** menu icon and select **More > Copy**.
   - To copy a row or tab, click the **Copy to clipboard** icon.
   - To duplicate an element, click **Duplicate**. The duplicated element is added next to the original one. Proceed to step 6.
   - To delete an element, click **Remove** for a panel or **Delete** for any other element, and then confirm you want to delete it. Proceed to step 7. Grafana deletes a row or tab that doesn't contain any panels without asking for confirmation.

   Dashboard controls can't be copied.
   Alternatively, click the settings icon in the actions tooltip to open the sidebar, and then use the **Copy**, **Duplicate**, or **Delete** options at the top of the sidebar.

5. If you copied an element, navigate to the part of the dashboard where you want to add the copied element, and click **Paste panel**, **Paste row**, or **Paste tab**.

6. Update the copied or duplicated element if needed.

7. Click **Save**.

8. (Optional) Enter a description of the changes you've made.

9. Click **Save**.

10. Select **Viewing** in the dashboard mode drop-down list.

> **Note**
>
> For repeated instances of a row or tab, the **Copy to clipboard**, **Duplicate**, and **Delete** options are disabled in the actions tooltip, because you can't act on a repeated instance individually.
> Use these options on the original row or tab instead.

## Copy a dashboard

To make a copy of a dashboard, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Click the **Save** drop-down list and select **Save as copy**.

4. (Optional) Specify the name, folder, description, and whether or not to copy the original dashboard tags for the copied dashboard.

   By default, the copied dashboard has the same name as the original dashboard with the word "Copy" appended and is in the same folder.

5. Click **Save**.

You're now in the copied dashboard.

## Save a dashboard as a template

You can save a dashboard as a custom template, which gives you and your team a consistent starting point for new dashboards.
A custom template lets you apply your organization's preferred layout, panels, and settings.

For directions on how to do this, refer to the [Create custom dashboards templates](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#create-custom-dashboard-templates) documentation.

## Frequently asked questions

**How do I create a dashboard in Grafana?**

To create a dashboard, select New → New dashboard, then Add visualization.
Choose the data source you want to query, build your query, and pick a visualization type (time series, table, stat, and so on) to display the results.
Add as many panels as you need, then click Save dashboard to keep it.

**How do I add a panel to a dashboard?**

Open the dashboard in edit mode and click Add → Visualization.
Select a data source, write or build your query, choose how to visualize the results, and adjust the panel options on the right.
Click Apply to add the panel to the dashboard, then Save to persist your changes.

**Do I need to know my data source's query language?**

In most cases, yes.
Building effective dashboards requires understanding how to query your data source so you can retrieve the information you want to visualize.
Grafana provides visualization and editing tools, but the query syntax depends on the data source you're using.

### Template variable rule

Show or hide a panel dynamically based on a variable value.
You can select any variable that's configured for the dashboard and choose from the following operators for maximum flexibility:

- Equals
- Not equals
- Matches (regular expression values)
- Not matches (regular expression values)

You can [add more variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables) if you need to without leaving the dashboard.

### Time range less than rule

Show or hide a panel if the dashboard time range is shorter than the selected time range.
This ensures that as you change the time range of the dashboard, you only see data relevant to that time period.

# Create dashboards

Dashboards and panels allow you to show your data in visual form.
Each panel needs at least one query to display a visualization.

**Before you begin:**

- Ensure that you have the proper permissions. For more information about permissions, refer to [About users and permissions](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/).
- Understand the query language of the target data source.

> **Tip**
>
> The following directions guide you through building a dashboard from the empty state.
> You can also start from templates, including custom templates created by your organization, or suggestions.
> For more information, refer to [Create dashboards from templates and suggestions](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/).

## Create a dashboard

To create a dashboard, follow these steps:

1. Click **Dashboards** in the main menu.
2. Click **New** and select **New dashboard**.
3. Do one of the following:
   - Create a dashboard with Grafana Assistant by describing what you want to build. You can also [attach a template](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#start-from-an-empty-dashboard) for Assistant to adapt (public preview only). Make sure to save your dashboard.
   - Click **+ Add visualization**. Then proceed to the next step.

![Empty dashboard](https://grafana.com/media/docs/grafana/dashboards/screenshot-empty-dashboard-v13.4.png)

1. On the new panel, select one of the following options:

   - **Configure visualization**: Opens panel edit mode with the default data source for your instance preselected. Configure a query and set panel and visualization options.

   - **Use saved query**: Opens the **Saved queries** drawer. Select a query, and Grafana adds the panel with suggested visualization applied.

     Then, go to step 12.

   - **Use library panel**: Opens a drawer with a list of library panels. Select a library panel, and Grafana adds the panel.

     Then, go to step 12.

   > **Note**
   >
   > [Saved queries](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries) is only available on Grafana Enterprise and Grafana Cloud.

2. If you want to change the panel data source, in the **Queries** tab, click the **Data source** drop-down list and do one of the following:

   - Select one of your existing data sources.
   - Click **Open advanced data source picker** to select one of the Grafana [built-in special data sources](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources) or to configure a new data source (Admins only).

   For more information about data sources, refer to [Data sources](https://grafana.com/docs/grafana/v13.4/datasources/) for specific guidelines.

3. To create a query, do one of the following:
   - Write or construct a query in the query language of your data source.
   - Open the **Saved queries** drop-down menu and click **Replace query** to reuse a [saved query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#saved-queries).

4. (Optional) To [save the query](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/query-transform-data/#save-a-query) for reuse, click the **Saved queries** drop-down menu and select **Save query**.

5. Click **Refresh** to query the data source.

6. Select a suggested visualization or click **All visualizations** and select one from the full list.

![Visualization selector](https://grafana.com/media/docs/grafana/panels-visualizations/screenshot-viz-suggestions-v13.2.png)

Grafana displays a preview of your query results with the visualization applied.

For more information about configuring individual visualizations, refer to [Visualizations options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/).

1. (Optional) If the panel supports it, choose an option from the **Panel styles** section in the panel editor sidebar. Each style shows a live preview of how it changes the visualization. Clicking a style applies it to the panel.

   For more information about Panel styles, refer to the [Panel editor documentation](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-editor-overview/#panel-styles).

2. Refer to the following documentation for ways you can adjust panel settings.

   While not required, most visualizations need some adjustment before they properly display the information that you need.

   - [Configure standard options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-standard-options/)
   - [Visualization-specific options](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/visualizations/)
   - [Configure value mappings](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-value-mappings/)
   - [Configure thresholds](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-thresholds/)
   - [Override field values](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/configure-overrides/)

3. Enter a title and description for the panel or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

4. Click **Save**.

5. Enter a title and description for the dashboard or have Grafana create them using [generative AI features](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/manage-dashboards/#set-up-generative-ai-features-for-dashboards).

6. Select a folder, if applicable.

7. Click **Save**

8. Click **Back**.

9. Select **Viewing** in the dashboard mode drop-down list.

## Dashboard edit

Now that you've created a basic dashboard, you can augment it with more options, which is explained in the following sections:

- [The sidebar and toolbar](#the-sidebar-and-toolbar): Learn about editing without leaving the dashboard.
- [Navigate using the content outline](#navigate-using-the-content-outline): Learn how to quickly navigate to any dashboard element with the content outline.
- [Edit a dashboard](#edit-a-dashboard): Learn how to edit a dashboard.
- [Undo and redo changes](#undo-and-redo-changes): Learn how to revert and reinstate changes while you edit.

### The sidebar and toolbar

The *sidebar* allows you to make changes without leaving the dashboard, by displaying options associated with the part of the dashboard that's in focus.

The *toolbar* is next to the sidebar, and it includes options that are useful to have available all the time.

The following image shows the parts of the sidebar and the toolbar.
Hover your cursor over the numbers to display descriptions of the toolbar options (descriptions also follow the image):

![An annotated image of the sidebar and toolbar](https://grafana.com/media/docs/grafana/dashboards/screenshot-edit-mode-imagemap-v13.3.2.png)

**Add new element**: Click to open the sidebar with add options. Click again to close. Edit mode only.

**Dashboard options**: Click the icon to open the sidebar and access dashboard options. Click again to close. Edit mode only.

**Feedback**: Submit feedback on the new editing experience. Edit mode only.

**Edit as code**: Edit the dashboard JSON. Click again to close. Edit mode only.

**Export**: Click to display [export](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/share-dashboards-panels/#export-dashboards) options.

**Content outline**: Navigate a dashboard using the [Content outline](#navigate-using-the-content-outline).

**Filters overview**: Open the filters overview drawer.

**Dashboard insights**: View [dashboard analytics](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/assess-dashboard-usage/) including information about users, activity, and query counts.

**Hide**: Click to hide the sidebar and toolbar.

The toolbar is displayed in both edit and view mode, but the **Dashboard options**, **Feedback**, and **Edit as code** icons aren't available in view mode.

The available configuration options in the sidebar differ depending on the selected dashboard element:

- **Dashboards**: High-level options are in the sidebar and further configuration options are in the **Settings** page.
- **Groupings (rows and tabs)**: All configuration options are available in the sidebar.
- **Panels**: High-level options are in the sidebar and further configuration options are in the **Edit panel** view.

#### Open the sidebar for an element

In edit mode, open the sidebar for an element or dashboard control by hovering over it to display the actions tooltip, and then click the element's settings icon.

This applies to:

- Panels
- Rows and tabs (groupings)
- Dashboard controls: filters, variables, annotations, and links

The actions tooltip is also displayed when keyboard focus moves onto the element.
Press `Tab` to move into the tooltip actions and `Escape` to close it.

You can also open the sidebar in the following ways, independent of an element:

- **Dashboard options icon**: Click the **Dashboard options** icon in the toolbar to open the sidebar with the dashboard options.
- **Adding a dashboard element**: When you add any dashboard element, the sidebar opens with the configuration options for the new element.
- **Edit auto layout**: When you try to resize a panel in an auto grid layout, click **Edit auto layout** to open the layout options in the sidebar.

When the sidebar is already open, selecting another element updates the sidebar to show that element's options.

#### Docked and undocked sidebar

You can choose to use the sidebar docked or undocked by clicking the **Dock/Undock** icon in the sidebar.
When the sidebar is docked, the content of the dashboard resizes to accommodate the sidebar.
When it's undocked, the sidebar floats on top of the dashboard content.
In edit mode, the sidebar is docked by default and in view mode, it's undocked.

> **Note**
>
> On mobile devices, the sidebar is docked by default in edit mode.

The following table describes how the sidebar behaves when docked or undocked in *edit mode*:

| Docked                                                                      | Undocked                                                                                   |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| After the sidebar is open, it remains open regardless of where you click.   | The sidebar closes if you don't select a dashboard element.                                |
| The sidebar displays dashboard options when you click the dashboard canvas. | The sidebar only displays dashboard options when you click the **Dashboard options** icon. |

When you dock or undock the sidebar, your choice is persisted for all dashboards you use in that Grafana instance, across sessions, by way of your browser's local storage.
You can clear this selection by clearing the following keys in your local storage:

- For view mode: `grafana.ui.sidebar.dashboard-view.docked`
- For edit mode: `grafana.ui.sidebar.dashboard.docked`

You can also resize both the sidebar and toolbar.
You can only resize the toolbar when the sidebar is closed and not docked, however, you can do so in view or edit mode.
Your resizing changes persist until you change them.

### Navigate using the content outline

The **Content outline** provides a tree-like structure that shows you all the parts of the dashboard and their relationships to each other, including panels, rows, tabs, and variables.
The outline also lets you quickly navigate the dashboard and is available in both view and edit modes (note that variables are only included in edit mode).

![Dashboard with outline open](https://grafana.com/media/docs/grafana/dashboards/screenshot-content-outline-v13.3.2.png)

To navigate the dashboard using the outline, follow these steps:

1. Navigate to the dashboard you want to view or update.

2. In the right toolbar, click the **Content outline** icon to open it.

3. Do one of the following:
   - Expand the outline to find the part of the dashboard you want to view or update.
   - Enter the name of the element in the outline search bar.

4. Click the tree item to navigate that part of the dashboard.

### Edit a dashboard

When you're editing a dashboard, clicking an element selects it and clicking it again clears the selection.
To open the sidebar for the element, hover over it and select the element's settings icon.

To edit a dashboard, follow these steps:

> **Note**
>
> Editing a dashboard, including building one with Grafana Assistant, isn't available on small screens

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:

   | Update                  | Action                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
   | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | Edit dashboard settings | Click the **Dashboard options** icon to access dashboard settings in the sidebar.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
   | Add more panels         | <p>Click the **Add new element** icon and select **Panel**.</p><p>You can also hover your cursor on the dashboard to display the **Add panel** button. This is helpful if you want to ensure that you add a new panel within a grouping.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
   | Add dashboard controls  | Click **Add new element** and select one of the following: <ul><li>[Filter and Group by](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-filters-and-group-by-controls)</li><li>[Variable](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables)</li><li>[Annotation query](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-annotation-queries)</li><li>[Link](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-links)</li></ul> |
   | Group panels            | Group panels in any of the following ways depending on your needs:<ul><li>Click the **Add new element** icon and select **Add row/Group into rows** or **Add tab/Group into tabs**.</li><li>Hover your cursor on the dashboard to display the **Group panels** button and select a grouping option.</li><li>Hold `Shift` and click the panels you want to group, and then select a grouping option from the sidebar or [the bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions).</li></ul><p>For more information on groupings, refer to [Panel groupings](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/).</p>                                  |
   | Edit panels             | <p>Hover your cursor over any part of a panel to display the [actions tooltip](https://grafana.com/docs/grafana/v13.4/visualizations/panels-visualizations/panel-overview/#actions-tooltip), which has the following options: **Edit visualization**, **Panel settings**, **Duplicate**, **Remove**, **Expand**, and **More actions**.</p><p>Click the **Edit visualization** icon to open the panel editor, or the **Panel settings** icon to access high-level panel options in the sidebar. To copy the panel, click the **More actions** menu icon and select **More > Copy**.</p>                                                                                                                                                           |
   | Delete multiple panels  | Hold `Shift` and click the panels you want to update, hover your cursor over one of them to display the [bulk actions tooltip](#group-and-delete-multiple-panels-with-bulk-actions), and then click **Delete**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
   | Edit dashboard controls | <p>Hover your cursor over any part of a dashboard control to display the actions tooltip, which has the following options: a settings icon, such as **Variable settings** or **Filter settings**, **Duplicate**, and **Delete**. Click the settings icon to access options in the sidebar. For some controls, the tooltip also includes an **Edit query** or **Edit values** option.                                                                                                                                                                                                                                                                                                                                                             |
   | Edit rows and tabs      | <p>Hover your cursor over any part of a row header or a tab to display the actions tooltip, which has the following options: **Row settings** or **Tab settings**, **Copy to clipboard**, **Duplicate**, and **Delete**.</p><p>Click **Row settings** or **Tab settings** to access grouping settings in the sidebar.</p>                                                                                                                                                                                                                                                                                                                                                                                                                        |
   | Change layouts          | Hover your cursor over a row or tab and click **Row settings** or **Tab settings**, or click the **Dashboard options** icon, to open the sidebar and access layout options. For more information, refer to [panel layout options](#panel-layouts).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
   | Undo or redo changes    | Click the **Undo** or **Redo** icon at the top of the dashboard, next to the **Save** button. For more information, refer to [Undo and redo changes](#undo-and-redo-changes).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

4. When you've finished making changes, click **Save**.

5. (Optional) Enter a description of the changes you've made.

6. Click **Save**.

7. Click **Back**, if needed.

8. Select **Viewing** in the dashboard mode drop-down list.

### Group and delete multiple panels with bulk actions

When you select more than one panel, you can group or delete them all at once, with the bulk actions menu.
This lets you make these changes directly on the dashboard, without opening the sidebar.

To group or delete multiple panels, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hold `Shift` and click each panel you want to select.

   A dotted blue line surrounds the selected panels.

4. Hover your cursor over any of the selected panels to display the actions tooltip.

   The tooltip shows the number of panels selected, including their [repeated instances](#configure-repeat-options).
   If you select only one panel that repeats, the tooltip displays single-panel options, and not bulk actions.

5. Choose one of the following:
   - **Group into row**: Moves the selected panels into a new row.
   - **Group into tab**: Moves the selected panels into a new tab.
   - **Delete**: Deletes all the selected panels.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save**.

9. Select **Viewing** in the dashboard mode drop-down list.

If you hover over a panel that isn't part of your selection, the tooltip displays single-panel options instead.

When grouping isn't available for your selection, for example because the selected panels are in different rows, hover your cursor over one of the selected panels to display a tooltip explaining why.

### Undo and redo changes

While you're editing a dashboard, you can revert a change with the **Undo** option and reinstate it with **Redo**.
The **Undo** and **Redo** icons are at the top of the dashboard, next to the **Save** button:

- Click the **Undo** icon to revert the most recent change.
- Click the **Redo** icon to reinstate the change you most recently reverted.

Grafana keeps up to 100 changes in the undo and redo history.
That means you can continue clicking **Undo** to keep undoing changes you've made, or **Redo** to keep reinstating changes, even if you've saved the dashboard.
Hover your cursor over the icons to display a tooltip with the change you're about to revert or reinstate:

[Screen recording of three changes being reverted and one reinstated](https://grafana.com/media/docs/grafana/dashboards/screenrecord-undo-redo-stack-v13.4.mp4)

While the undo and redo options aren't available when you're in the panel editor, you can undo and redo those panel changes when you go back to the dashboard.
If you make multiple changes to the panel before returning to the dashboard, all the changes are reverted or reinstated as a batch.

Keep the following undo and redo behavior in mind:

- **Options disabled when there are no changes**: **Undo** is disabled until you make a change, and **Redo** is disabled until you undo a change.
- **History resets in a new session**: You can't undo changes from a previous edit session, even if you haven't saved them.
- **Limited history**: Grafana keeps up to 100 changes in the history. When the limit is reached, the oldest changes are removed first.

## Panel layouts

Panel layouts control the size and arrangement of panels in the dashboard.
There are two panel layout options:

- **Custom**: You can position and size panels individually. This is the default selection for a new dashboard. **Show/hide rules** are not supported.
- **Auto grid**: Panels resize and fit automatically to create a uniform grid. You can't make manual changes to this layout. **Show/hide rules** are supported.

When you first create a dashboard, the default layout is **Auto**.
However, you can change this default in the dashboard settings.

### Auto grid layout

In the auto grid layout, panels are automatically sized and positioned as you add them.
There are default parameters to constrain the layout, and you can update these to have more control over the display:

| Option            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Min column width  | Choose from **Standard**, **Narrow**, **Wide**, or **Custom**, for which you can enter the minimum width in pixels.                                                                                                                                                                                                                                                                                                                                                                          |
| Max columns       | Set a number up to 10.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Row height        | Choose from **Standard**, **Short**, **Tall**, and **Custom**, for which you can enter the row height in pixels. The named sizes are the same as for **Row height**: **Short** is 168 pixels, **Standard** is 320 pixels, and **Tall** is 512 pixels.                                                                                                                                                                                                                                        |
| Fill screen       | <p>Toggle the switch on to have the panel fill the entire height of the screen. If the panel is in a row, the **Fill screen** toggle for the row must also be enabled (refer to [grouping configuration options](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-groupings/#grouping-configuration-options)).</p><p>When **Fill screen** is toggled on, the [Auto fit](#auto-fit-panels-to-content) option isn't available.</p> |
| Auto fit          | Toggle the switch on to size panels to their content instead of to a fixed row height. This option is available only when the **Fill screen** option is toggled off, and Grafana hides **Fill screen** when **Auto fit** is toggled on. For more information, refer to [Auto fit panels to content](#auto-fit-panels-to-content). (Public preview)                                                                                                                                           |
| Min height        | Only displayed when **Auto fit** is toggled on. The smallest height a panel can have. Choose from **None**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 2000. When you select **None**, a panel can shrink to the height of its content.                                                                                                                                                                                           |
| Max height        | Only displayed when **Auto fit** is toggled on. The largest height to which a panel can grow. Choose from **Unlimited**, **Short**, **Standard**, **Tall**, or **Custom**. For **Custom**, enter a height in pixels from 50 to 10000. The default is **Unlimited**.                                                                                                                                                                                                                          |
| Match row heights | Only displayed when **Auto fit** is toggled on. Controls how panels that share a row line up. This option is on by default, which stretches all panels in a row to the height of the tallest panel. Turn it off to have each panel keep its own height. Panels that don't auto fit maintain the row height.                                                                                                                                                                                  |

If you try to resize a panel in auto grid layout, a dialog box opens with the following options:

- **Edit auto layout**: Adjust the layout configuration.
- **Switch to custom layout**: Resize and position panels manually.

If you're working in a tab, the layout type indicator is automatically displayed. To see which layout type is active for a row, hover your cursor over that row to display the indicator.

![Dashboard showing auto layout indicators](https://grafana.com/media/docs/grafana/dashboards/screenshot-auto-layout-indicators-v13.3.2.png)

For repeated panels, this interaction is available on the last panel in the group.

#### Auto fit panels to content

> **Public preview**
>
> Auto fit is in public preview. Enable it with the `grafana.dashboardsAutoHeightPanels` feature toggle.

By default, the auto grid layout gives every panel the same fixed height, which you set with **Row height**.
With the **Auto fit** option enabled, each panel sets its height to match its content, within a minimum and maximum height range that you choose.
For example, when you lower the **Min height** selection, a short text panel doesn't leave empty space.
Alternatively, when you set the **Max height** to **Unlimited**, a long table can show all of its rows without an inner scroll bar.

Auto fit only works with the table and text visualizations.
Other visualizations keep the row height, even when you turn on **Auto fit**.

##### Auto fit behavior

- **Unsupported panels**: Rows that include a panel that doesn't support auto fit are always at least as tall as the row height.
- **Shorter rows**: In rows where every panel auto fits, setting **Min height** lower than the row height makes the row shorter, so there's no empty space below short panels.
- **Content overflow**: If a panel's content is taller than the **Max height** setting, the panel stops growing. The panel header stays in place, and the content scrolls.
- **Pagination**: Panels that paginate their content work differently. For example, when you turn on **Enable pagination** in the options of a table panel with a max height, the panel shows as many rows per page as will fit.
  With **Max height** set to **Unlimited**, the panel grows to show all of its content, so there's no page height to fit.

##### Override auto fit for a panel

You can override the layout setting for individual table and text panels.
When you select a panel with one of these visualizations, the **Auto fit** section in the sidebar offers the following choices:

- **Default**: The panel follows the layout setting.
- **On**: The panel fits to its content, even when **Auto fit** is off for the layout.
- **Off**: The panel keeps the row height, even when **Auto fit** is on for the layout.

Repeated panels use the same setting as the panel they repeat.

### Update panel layout

To update the panel layout, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Do one of the following:
   - To update the dashboard layout, click the **Dashboard options** icon to open the sidebar.
   - To update the layout of a row or tab, hover your cursor over it and click **Row settings** or **Tab settings** in the actions tooltip to open the sidebar.

4. Under **Layout**, select **Custom** or **Auto**.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Configure repeat options

You can configure Grafana to dynamically add panels, rows, or tabs to a dashboard based on the value of a variable.
Variables dynamically change your queries across all panels, rows, or tabs in a dashboard.

This only applies to queries that include a multi-value variable.

To configure repeats, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Repeat options** section.

5. Select the **Repeat by variable**.

6. For panels in a custom layout, set the following options:
   1. Under **Repeat direction**, choose one of the following:
      - **Horizontal** - Arrange panels side-by-side. Grafana adjusts the width of a repeated panel. You can’t mix other panels on a row with a repeated panel.
      - **Vertical** - Arrange panels in a column. The width of repeated panels is the same as the original, repeated panel.
   2. If you selected **Horizontal**, select a value in the **Max per row** drop-down list to control the maximum number of panels that can be in a row.

7. (Optional) To provide context to dashboard users, add the variable name to the panel, row, or tab title.

8. When you've finished setting the repeat option, click **Save**.

9. (Optional) Enter a description of the changes you've made.

10. Click **Save**.

11. Select **Viewing** in the dashboard mode drop-down list.

### Repeating rows and tabs and the Dashboard special data source

If a row includes panels using the special [Dashboard data source](https://grafana.com/docs/grafana/v13.4/datasources/#special-data-sources)—the data source that uses a result set from another panel in the same dashboard—then corresponding panels in repeated rows will reference the panel in the original row, not the ones in the repeated rows.
The same behavior applies to tabs.

For example, in a dashboard:

- `Row 1` includes `Panel 1A` and `Panel 1B`
- `Panel 1B` uses the results from `Panel 1A` by way of the `-- Dashboard --` data source
- Repeating row, `Row 2`, includes `Panel 2A` and `Panel 2B`
- `Panel 2B` references `Panel 1A`, not `Panel 2A`

## Show/hide rules

You can configure panels, rows, and tabs to be shown or hidden based on rules.
For example, you can set a panel to be hidden if there's no data returned by a query or a tab to only be shown if a specific variable value is present.

There are three types of show/hide rules to choose from:

- [Query result](#query-result-rule)
- [Template variable](#template-variable-rule)
- [Time range less than](#time-range-less-than-rule)

For steps to create show/hide rules, refer to [Configure show/hide rules](#configure-showhide-rules).

> **Note**
>
> You can only configure show/hide rules for panels in the **Auto grid** layout. Set the panel layout at the dashboard, row, or tab-level.

### Query result rule

Show or hide a panel based on whether or not the query returns any results.
The rule provides **Has data** and **No data** options, so you can choose to show or hide the panel based on the presence or absence of data.

For example, if you have a dashboard with several panels and only want panels that return data to appear, set the rule as follows:

- Panel visibility > Show
- Query result > Has data

Alternatively, you might also want to troubleshoot a dashboard with several panels to see which ones contain broken queries that aren't returning any results.
In this case, you'd set the rule as follows:

- Panel visibility > Show
- Query result > No data

### Template variable rule

Show or hide a panel, row, or tab dynamically based on a variable value.
You can select any variable that's configured for the dashboard and choose from the following operators for maximum flexibility:

- Equals
- Not equals
- Matches (regular expression values)
- Not matches (regular expression values)

You can [add more variables](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-dashboard/dashboard-controls/#add-variables) if you need to without leaving the dashboard.

### Time range less than rule

Show or hide a panel, row, or tab if the dashboard time range is shorter than the selected time range.
This ensures that as you change the time range of the dashboard, you only see data relevant to that time period.

For example, a dashboard that's tracking adoption of a feature over time has the following setup:

- Dashboard time range is **Last 7 days**
- One panel tracks weekly stats
- One panel tracks daily stats

For the panel tracking weekly stats, a rule is set up to hide it if the dashboard time range is less than 7 days.
For the panel tracking daily stats, a rule is set up to hide it if the dashboard time range is less 24 hours.
This configuration ensures that these time-based panels are only displayed when enough time has passed to make them relevant.

For this rule type, you can select time ranges from **5 minutes** to **5 years**.

### Configure show/hide rules

To configure a show/hide rule, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, or tab you want to update and click its settings icon, for example **Panel settings**, in the actions tooltip to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Show / hide rules** section.

5. Select **Show** or **Hide** to set whether the panel, row, or tab is shown or hidden based on the rules outcome.

6. Click **+ Add rule**.

7. Select a rule type:
   - **Query result**: Show or hide a panel based on query results. Choose from **Has data** and **No data**.
   - **Template variable**: Show or hide the panel, row, or tab dynamically based on the variable value. Select a variable and operator, and enter a value.
   - **Time range less than**: Show or hide the panel, row, or tab if the dashboard time range is shorter than the selected time range. Select a time range from **5 minutes** to **5 years**.

8. If you've configured multiple rules, the **Match rules** option displays. Select one of the following:
   - **Match all**: The panel, row, or tab is shown or hidden only if *all* the rules are matched.
   - **Match any**: The panel, row, or tab is shown or hidden if *any* of the rules are matched.

9. When you've finished setting rules, save the dashboard.

10. (Optional) Enter a description of the changes you've made.

11. Click **Save**.

12. Select **Viewing** in the dashboard mode drop-down list.

Hidden panels, rows, or tabs aren't visible when the dashboard is in view mode.
In edit mode, hidden dashboard elements are displayed with an icon or overlay indicating this.

## Move a panel

To move a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to move.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click the panel title and drag the panel to another row or tab, or to a new position on the dashboard.

   If the panel doesn't have a title, hover your cursor over the panel to display the actions tooltip, and drag the panel by the drag handle in the tooltip.

   If the dashboard has groupings, you can only move the panel to another grouping.

5. When the new position is highlighted in a solid blue line, drop the panel.

6. Click **Save**.

7. (Optional) Enter a description of the changes you've made.

8. Click **Save** again.

9. Select **Viewing** in the dashboard mode drop-down list.

## Resize a panel

When your dashboard or grouping has a **Custom** layout, you can manually resize a panel.

To resize a panel, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Navigate to the panel you want to resize.

   If the dashboard is large, open the **Content outline** and use it to navigate to the panel.

4. Click and drag the lower-right corner of the panel to change the size of the panel.

5. Click **Save**.

6. (Optional) Enter a description of the changes you've made.

7. Click **Save**.

8. Select **Viewing** in the dashboard mode drop-down list.

## Copy, duplicate, or delete dashboard elements

You can copy and paste, duplicate, or delete any dashboard element using the actions tooltip or the sidebar.
To delete several panels at once, you can also use the bulk actions tooltip; refer to [Group and delete multiple panels with bulk actions](#group-and-delete-multiple-panels-with-bulk-actions).

To manage dashboard elements, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Hover your cursor over the panel, row, tab, or dashboard control you want to update to display the actions tooltip.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. In the actions tooltip, do one of the following:

   - To copy a panel, click the **More actions** menu icon and select **More > Copy**.
   - To copy a row or tab, click the **Copy to clipboard** icon.
   - To duplicate an element, click **Duplicate**. The duplicated element is added next to the original one. Proceed to step 6.
   - To delete an element, click **Remove** for a panel or **Delete** for any other element, and then confirm you want to delete it. Proceed to step 7. Grafana deletes a row or tab that doesn't contain any panels without asking for confirmation.

   Dashboard controls can't be copied.
   Alternatively, click the settings icon in the actions tooltip to open the sidebar, and then use the **Copy**, **Duplicate**, or **Delete** options at the top of the sidebar.

5. If you copied an element, navigate to the part of the dashboard where you want to add the copied element, and click **Paste panel**, **Paste row**, or **Paste tab**.

6. Update the copied or duplicated element if needed.

7. Click **Save**.

8. (Optional) Enter a description of the changes you've made.

9. Click **Save**.

10. Select **Viewing** in the dashboard mode drop-down list.

> **Note**
>
> For repeated instances of a row or tab, the **Copy to clipboard**, **Duplicate**, and **Delete** options are disabled in the actions tooltip, because you can't act on a repeated instance individually.
> Use these options on the original row or tab instead.

## Copy a dashboard

To make a copy of a dashboard, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Click the **Save** drop-down list and select **Save as copy**.

4. (Optional) Specify the name, folder, description, and whether or not to copy the original dashboard tags for the copied dashboard.

   By default, the copied dashboard has the same name as the original dashboard with the word "Copy" appended and is in the same folder.

5. Click **Save**.

You're now in the copied dashboard.

## Save a dashboard as a template

You can save a dashboard as a custom template, which gives you and your team a consistent starting point for new dashboards.
A custom template lets you apply your organization's preferred layout, panels, and settings.

For directions on how to do this, refer to the [Create custom dashboards templates](https://grafana.com/docs/grafana/v13.4/visualizations/dashboards/build-dashboards/create-template-dashboards/#create-custom-dashboard-templates) documentation.

## Frequently asked questions

**How do I create a dashboard in Grafana?**

To create a dashboard, select New → New dashboard, then Add visualization.
Choose the data source you want to query, build your query, and pick a visualization type (time series, table, stat, and so on) to display the results.
Add as many panels as you need, then click Save dashboard to keep it.

**How do I add a panel to a dashboard?**

Open the dashboard in edit mode and click Add → Visualization.
Select a data source, write or build your query, choose how to visualize the results, and adjust the panel options on the right.
Click Apply to add the panel to the dashboard, then Save to persist your changes.

**Do I need to know my data source's query language?**

In most cases, yes.
Building effective dashboards requires understanding how to query your data source so you can retrieve the information you want to visualize.
Grafana provides visualization and editing tools, but the query syntax depends on the data source you're using.

### Configure show/hide rules

To configure a show/hide rule, follow these steps:

1. Navigate to the dashboard you want to update.

2. Select **Editing** in the dashboard mode drop-down list.

3. Click the panel you want to update to open the sidebar, or click the **Dashboard options** icon to open it.

   If the dashboard is large, open the **Content outline** and use it to navigate to the part of the dashboard you want to update.

4. Expand the **Show / hide rules** section.

5. Select **Show** or **Hide** to set whether the panel is shown or hidden based on the rules outcome.

6. Click **+ Add rule**.

7. Select a rule type:
   - **Query result**: Show or hide a panel based on query results. Choose from **Has data** and **No data**.
   - **Template variable**: Show or hide the panel dynamically based on the variable value. Select a variable and operator, and enter a value.
   - **Time range less than**: Show or hide the panel if the dashboard time range is shorter than the selected time range. Select a time range from **5 minutes** to **5 years**.

8. If you've configured multiple rules, the **Match rules** option displays. Select one of the following:
   - **Match all**: The panel is shown or hidden only if *all* the rules are matched.
   - **Match any**: The panel is shown or hidden if *any* of the rules are matched.

9. When you've finished setting rules, save the dashboard.

10. (Optional) Enter a description of the changes you've made.

11. Click **Save** again.

12. Select **Viewing** in the dashboard mode drop-down list.

Hidden panels aren't visible when the dashboard is in view mode.
In edit mode, hidden dashboard panels are displayed with an icon or overlay indicating this.
