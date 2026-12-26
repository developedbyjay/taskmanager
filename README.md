# Task Manager CLI

A small task manager that runs in the terminal. I built it in TypeScript to practise classes and working with files.

## Features

- Add, edit, delete and complete tasks
- Give each task a due date and a priority (low, medium or high)
- Filter by priority, by status, or by tasks due in the next three days
- Sort by due date, priority or status
- Tasks are saved to `tasks.json`, so they are still there next time

## Run it

You need Node.js 18+ and pnpm.

```bash
git clone https://github.com/developedbyjay/taskmanager.git
cd taskmanager
pnpm install
npx tsx index.ts
```

```
📋 Task Manager CLI
1. Add Task
2. List Tasks
3. Mark Task as Done
4. Delete Task
5. Edit Task
6. Filter Task
7. Sort Tasks
8. Exit
```

A saved task looks like this:

```
#1 [pending] Buy milk (Due: Tue Jan 05 2027, Priority: high)
```

## Files

- `Task.ts`: the task itself
- `taskmanager.ts`: adding, filtering, sorting and saving
- `index.ts`: the menu
