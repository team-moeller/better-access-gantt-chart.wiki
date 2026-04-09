Some Links regarding to Frappe Gantt Chart

### GitHub Project: 
[https://github.com/frappe/gantt](https://github.com/frappe/gantt)

### CDN: 
[https://cdnjs.com/libraries/frappe-gantt](https://cdnjs.com/libraries/frappe-gantt)

### How to build a Gantt Chart in JavaScript with Frappe Gantt

[https://blog.logrocket.com/gantt-chart-javascript-frappe-gantt/](https://blog.logrocket.com/gantt-chart-javascript-frappe-gantt/)

### Comparison by Bryntum:

[https://bryntum.com/blog/creating-a-gantt-chart-with-frappe-gantt/](https://bryntum.com/blog/creating-a-gantt-chart-with-frappe-gantt/)

### Deep wiki

[https://deepwiki.com/frappe/gantt/6-usage-guide](https://deepwiki.com/frappe/gantt/6-usage-guide)

### Sample project:

List of view_modes
let AllModes = [QuarterDay, HalfDay, Day, Week, Month, Year];

[https://codesandbox.io/p/sandbox/using-frappe-gantt-chart-to-build-gantt-charts-in-javascript-539ne0?file=%2Fsrc%2Fscript.js%3A103%2C2](https://codesandbox.io/p/sandbox/using-frappe-gantt-chart-to-build-gantt-charts-in-javascript-539ne0?file=%2Fsrc%2Fscript.js%3A103%2C2)

### How to react on date changes (this could be the entry point to bring these changes to Access)
You’ll now be able to add new tasks to your Gantt chart. However, there’s a problem with updating the Gantt chart state. Try changing the date of a task by dragging or resizing it and then add a new task. After the new task is added, the task date changes back to its original value. To fix this, we’ll use two event listeners provided by Frappe Gantt: on_date_change and on_progress_change. First, import our date formatting function:
````
import { createFormattedDateFromStr } from "./utils/dateFunctions.js";
````
Now add the following properties in the Gantt chart constructor function’s options argument, below the custom_popup_html property:
````
        on_date_change: function (task, start, end) {
          updateDate(task, start, end);
        },
        on_progress_change: function (task, progress) {
          updateProgress(task, progress);
        },
````
The on_date_change listener accepts a callback function that’s called when a task date is changed. This function calls the updateDate function. The on_progress_change listener is called when a task progress value is changed. This function calls the updateProgress function. Let’s define the updateDate and updateProgress functions. Add the following lines below the addTask function:

````
function updateDate(task, start, end) {
  const startYear = start.getFullYear();
  const startMonth = start.getMonth();
  const startDay = start.getDate();
  const endYear = end.getFullYear();
  const endMonth = end.getMonth();
  const endDay = end.getDate();
  const startStr = createFormattedDateFromStr(
    startYear,
    startMonth + 1,
    startDay
  );
  const endStr = createFormattedDateFromStr(endYear, endMonth + 1, endDay);
  
  const taskToUpdate = tasks.find((tsk) => tsk.id === task.id);
  taskToUpdate.start = startStr;
  taskToUpdate.end = endStr;
  ganttChart.refresh(tasks);
}
function updateProgress(task, progress) {
  const taskToUpdate = tasks.find((tsk) => tsk.id === task.id);
  taskToUpdate.progress = progress;
  ganttChart.refresh(tasks);
}
````
The updateDate function uses the passed-in date arguments as well as our createFormattedDateFromStr utility function to get the new start and end date strings of the task. We then update the tasks state and refresh the Gantt chart with the new state.

The updateProgress function is similar to the updateDate function. We update the task progress, which does not require formatting like updating the start and end dates.