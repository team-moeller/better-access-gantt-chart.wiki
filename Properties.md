The following table contains the properties delivered by Frappe

**Legend** 
* A: Apperance  
* I: Intertaction  
* N: None of them  
  

A/B | Issue | Option | Description | Possible Values | Default
-- | -- | -- | -- | -- | --
 A | :white_check_mark: | ~~arrow_curve~~ | ~~Curve radius of arrows connecting dependencies~~ | ~~Any positive integer~~ | ~~5~~
 I | :white_check_mark: | ~~auto_move_label~~ | ~~Move task labels when user scrolls horizontally.~~ | ~~true, false~~ | ~~false~~
 A | :white_check_mark:| ~~bar_corner_radius~~ | ~~Radius of the task bar corners (in pixels)~~ | ~~Any positive integer~~ | ~~3~~
 A | :white_check_mark: | ~~bar_height~~ | ~~Height of task bars (in pixels)~~ | ~~Any positive integer~~ | ~~30~~
 A | :white_check_mark: | ~~container_height~~ | ~~Height of the container~~ | ~~auto - dynamic container height to fit all tasks - or any positive integer (for pixels)~~ | ~~auto~~
 A | :white_check_mark: | ~~column_width~~ | ~~Width of each column in the timeline~~ | ~~Any positive integer~~ | ~~45~~
 N | n/A | date_format | Format for displaying dates. | Any valid JS date format string | YYYY-MM-DD
 A | :white_check_mark: | ~~upper_header_height~~ | ~~Height of the upper header in the timeline (in pixels)~~ | ~~Any positive integer~~ | ~~45~~
 A | :white_check_mark: | ~~lower_header_height~~ | ~~Height of the lower header in the timeline (in pixels)~~ | ~~Any positive integer~~ | ~~30~~
 I | n/A | snap_at | Snap tasks at particular intervel while resizing or dragging. | Any interval (see below) | 1d
 I | n/A | infinite_padding | Whether to extend timeline infinitely when user scrolls | true, false | true
 A | n/A | holidays | Highlighted holidays on the timeline | Object mapping CSS colors to holiday types. Types can either be a) 'weekend', or b) array of strings or date objects or objects in the format {date: ..., label: ...} | { 'var(--g-weekend-highlight-color)': 'weekend' }
 N | n/A | is_weekend | Determines whether a day is a weekend | Function | (d) => d.getDay() === 0 \|\| d.getDay() === 6
 A | n/A | ignore | Ignored areas in the rendering | weekend or Array of strings or date objects (weekend can be present to the array also). | []
 A | :white_check_mark: | ~~language~~ | ~~Language for localization~~ | ~~ISO 639-1 codes like en, fr, es~~ | ~~en~~
 A | :white_check_mark: | ~~lines~~ | ~~Determines which grid lines to display.~~ | ~~none for no lines, vertical for only vertical lines, horizontal for only horizontal lines, both for complete grid.~~ | ~~both~~
 I | :white_check_mark: | ~~move_dependencies~~ | ~~Whether moving a task automatically moves its dependencies~~ | ~~true, false~~ | ~~true~~
 A | :white_check_mark: | ~~padding~~ | ~~Padding around task bars (in pixels)~~ | ~~Any positive integer~~ | ~~18~~
 I | :white_check_mark: | ~~popup_on~~ | ~~Event to trigger the popup display~~ | ~~click or hover~~ | ~~click~~
 I | :white_check_mark: | ~~readonly_progress~~ | ~~Disables editing task progress.~~ | ~~true, false~~ | ~~false~~
 I | :white_check_mark: | ~~readonly_dates~~ | ~~Disables editing task dates~~ | ~~true, false~~ | ~~false~~
 I | :white_check_mark: | ~~readonly~~ | ~~Disables all editing features~~ | ~~true, false~~ | ~~false~~
 A | :white_check_mark: | ~~scroll_to~~ | ~~Determines the starting point when chart is rendered~~ | ~~today, start, end, or a date string~~ | ~~today~~
 A | :white_check_mark: | ~~show_expected_progress~~ | ~~Shows expected progress for tasks~~ | ~~true, false~~ | ~~false~~
 I | :white_check_mark: | ~~today_button~~ | ~~Adds a button to navigate to today’s date~~ | ~~true, false~~ | ~~true~~
 A | :white_check_mark: | ~~view_mode~~ | ~~The initial view mode of the Gantt chart~~ | ~~Day, Week, Month, Year~~ | ~~Day~~
 I | :white_check_mark: | ~~view_mode_select~~ | ~~Allows selecting the view mode from a dropdown~~ | ~~true, false~~ | ~~false~~