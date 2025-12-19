# Daily Task Management App - Design Guidelines

## Design Approach

**System Selected**: Linear-inspired productivity design with Material Design influences
**Justification**: Task management requires clarity, efficiency, and information density. Linear's clean aesthetic with strong typography hierarchy and subtle interactions perfectly suits employee productivity tools.

**Key Principles**:
- Information density over visual flair
- Clear status indicators and task hierarchy
- Efficient scanning and filtering
- Minimal friction for task creation/updates

## Typography

**Font Stack**: Inter (via Google Fonts)
- **Headings**: font-semibold, text-2xl to text-sm
- **Body Text**: font-normal, text-base (16px)
- **Task Titles**: font-medium, text-lg
- **Metadata** (dates, status): font-normal, text-sm, reduced opacity (60%)
- **Table Headers**: font-semibold, text-xs, uppercase, letter-spacing-wide

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 3, 4, 6, 8, 12
- Component padding: p-4, p-6
- Section spacing: gap-4, gap-6
- Card margins: mb-4, mb-6
- Form field spacing: space-y-4

**Grid Structure**: 
- Main container: max-w-7xl mx-auto px-4
- Dashboard: Sidebar (w-64) + Main content (flex-1)
- Task cards: Single column on mobile, maintain on desktop for readability

## Component Library

### Navigation
- **Top Bar**: Fixed header with app name, user profile dropdown, logout
- **Manager Sidebar**: Role indicator, "All Tasks" view, filter controls panel
- **Employee View**: Simple top navigation with "My Tasks" and "Create Task" button

### Task Components
- **Task Card**: Rounded borders (rounded-lg), subtle shadow, hover state with slight elevation
  - Title (prominent)
  - Description (truncated with "Read more")
  - Status badge (pill-shaped, color-coded: neutral, blue, green)
  - Date display
  - Edit button (employees only)
  
- **Status Badges**: 
  - Not Started: neutral treatment
  - In Progress: blue accent
  - Completed: green accent
  - Use icons from Heroicons alongside text

### Forms
- **Task Creation Modal**: Overlay with backdrop blur
  - Large text input for title
  - Textarea for description
  - Date picker (native HTML5)
  - Status dropdown
  - Action buttons: Cancel (ghost) + Save (solid)
  
- **Filters Panel** (Manager view):
  - Search input with icon (magnifying glass)
  - Employee dropdown/multi-select
  - Date range picker
  - Status checkboxes
  - Clear filters button

### Data Display
- **Task List**: 
  - Group by date sections with date headers (font-semibold, text-sm)
  - Alternating row subtle backgrounds for scanability
  - Empty state: Centered icon + message ("No tasks found")

### Interactions
- **Table/List Sorting**: Clickable headers with sort direction indicators
- **Quick Actions**: Three-dot menu on task cards for edit/delete
- **Toast Notifications**: Top-right corner for success/error messages

## Role-Based Layouts

### Employee Dashboard
- Prominent "Create Task" button (top-right, primary action)
- Task list filtered to user's tasks only
- Today's tasks highlighted at top
- Calendar view toggle option

### Manager Dashboard
- Left sidebar with persistent filters
- Main content: All employee tasks in chronological order
- Employee name prominently displayed on each task
- Summary stats at top: Total tasks, In Progress count, Completed count
- Export functionality button

## Images

**No Hero Images Required** - This is a productivity tool focused on efficiency.

**Profile Avatars**: Use placeholder initials in circular badges (Heroicons user-circle for defaults)

**Empty States**: Use subtle illustrations from unDraw or Heroicons for "No tasks" states

## Key Distinctions

- Prioritize data density and quick scanning
- Minimize decorative elements
- Focus on clear visual hierarchy through typography weight and spacing
- Ensure one-click access to primary actions
- Maintain consistent spacing rhythm throughout (gap-4 between cards, gap-6 between sections)
- Status indicators should be instantly recognizable through both color and iconography