# Asana Tasks Template

Liquid template for displaying Asana tasks assigned to you and due in the next 7 days on TRMNL e-ink displays.

## Template: `asanaTasksDue7Days.liquid`

### Features

- Clean, e-ink optimized design with high contrast
- Displays tasks grouped by due date
- Shows task name, project, and due date
- Handles up to 7 date groups with 3 tasks each
- Shows count of additional tasks if more than 3 per date
- "All caught up" message when no tasks are due
- Task counter in header
- Priority highlighting for high-priority tasks

### Expected Data Structure

The template expects a `tasks` array with the following structure:

```json
{
  "tasks": [
    {
      "gid": "1234567890",
      "name": "Complete project proposal",
      "due_on": "2026-01-25",
      "completed": false,
      "priority": "normal",
      "projects": [
        {
          "gid": "9876543210",
          "name": "Q1 Projects"
        }
      ]
    }
  ]
}
```

### Required Fields

- `tasks` (array): Array of task objects
  - `name` (string): Task title
  - `due_on` (string): Due date in YYYY-MM-DD format (ISO 8601)
  - `projects` (array): Array of project objects with `name` field
  - `priority` (string, optional): Set to "high" for priority highlighting

## Setting Up Asana API Integration

### 1. Get Your Asana Personal Access Token

1. Log into Asana
2. Go to Settings → Apps → Developer Apps
3. Create a new Personal Access Token
4. Copy the token (store it securely!)

### 2. Asana API Endpoint

Use the following API call to get tasks assigned to you:

```bash
GET https://app.asana.com/api/1.0/tasks?assignee=me&workspace=YOUR_WORKSPACE_GID&completed_since=now&opt_fields=name,due_on,projects.name,priority
```

**Parameters:**
- `assignee=me` - Gets tasks assigned to you
- `workspace=YOUR_WORKSPACE_GID` - Your workspace ID
- `completed_since=now` - Excludes completed tasks
- `opt_fields` - Specifies which fields to return

**Headers:**
```
Authorization: Bearer YOUR_PERSONAL_ACCESS_TOKEN
Accept: application/json
```

### 3. Filter Tasks Due in Next 7 Days

In your Terminus extension code, filter the tasks to only include those due in the next 7 days:

```ruby
# Example Ruby code for Terminus
today = Date.today
seven_days_from_now = today + 7

tasks_due_soon = tasks.select do |task|
  if task['due_on']
    due_date = Date.parse(task['due_on'])
    due_date >= today && due_date <= seven_days_from_now
  end
end
```

### 4. Example cURL Request

```bash
curl -X GET "https://app.asana.com/api/1.0/tasks?assignee=me&workspace=YOUR_WORKSPACE_GID&completed_since=now&opt_fields=name,due_on,projects.name,priority" \
  -H "Authorization: Bearer YOUR_PERSONAL_ACCESS_TOKEN" \
  -H "Accept: application/json"
```

### 5. Finding Your Workspace GID

```bash
curl -X GET "https://app.asana.com/api/1.0/workspaces" \
  -H "Authorization: Bearer YOUR_PERSONAL_ACCESS_TOKEN" \
  -H "Accept: application/json"
```

## Terminus BYOS Integration

### Directory Structure

If building this as a full Terminus plugin, organize it as:

```
asana-tasks/
├── .trmnlp.yml
└── src/
    ├── full.liquid          # This template
    ├── settings.yml
    └── shared.liquid
```

### Environment Variables

Store your Asana token as an environment variable:

```yaml
# .trmnlp.yml
custom_fields:
  asana_token: "{{ env.ASANA_TOKEN }}"
  workspace_gid: "{{ env.ASANA_WORKSPACE_GID }}"
```

### Sample Data for Testing

Create a `test_data.json` for local development:

```json
{
  "tasks": [
    {
      "gid": "1",
      "name": "Review pull requests",
      "due_on": "2026-01-23",
      "projects": [{"name": "Engineering"}]
    },
    {
      "gid": "2",
      "name": "Prepare presentation",
      "due_on": "2026-01-24",
      "priority": "high",
      "projects": [{"name": "Q1 Planning"}]
    },
    {
      "gid": "3",
      "name": "Update documentation",
      "due_on": "2026-01-26",
      "projects": [{"name": "Engineering"}]
    }
  ]
}
```

## Display Specifications

- **Screen size**: 800x480px (typical TRMNL display)
- **Container height**: 440px
- **Font**: System fonts with fallbacks for e-ink readability
- **Colors**: Black (#000000), white (#ffffff), gray (#666, #333)
- **Task limit**: 7 date groups, 3 tasks per group (configurable in template)

## Customization

### Adjust Task Display Limits

Change the `limit` values in the template:

```liquid
{% for date_group in tasks_by_date limit:7 %}  <!-- Max date groups -->
  {% for task in date_group.items limit:3 %}   <!-- Max tasks per date -->
```

### Modify Truncation Lengths

```liquid
<div class="task-name">{{ task.name | truncate: 60 }}</div>
<span class="task-project">{{ task.projects[0].name | truncate: 30 }}</span>
```

## Resources

- [Asana API Documentation](https://developers.asana.com/reference/tasks)
- [Asana API Quick Start](https://developers.asana.com/docs/quick-start)
- [TRMNL BYOS Documentation](https://docs.usetrmnl.com/go/diy/byos)
- [Liquid Template Documentation](https://shopify.github.io/liquid/)

## License

Public domain - use freely for your TRMNL displays!
