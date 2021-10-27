# All Interfaces

Any and all interfaces are exported. The interfaces that are missing the `Structure Response` subheading aren't too important/isn't the response type of a function.

## `SchoolSoft.LunchMenu`

The lunch menu interface for the `<SchoolSoft>.getLunchMenu()` function.

### Interface Structure

```ts
export interface LunchMenu {
  heading: string;
  menu: {
    title: string;
    lunch: string;
  }[];
}
```

### Structure Response

```ts
{
  heading,
  menu: [{
    title,
    lunch
  }]
}
```

## `SchoolSoft.NewsKeys`

Keys for the `SchoolSoft.News` interface.

### Interface Structure

```ts
export interface NewsKeys {
  heading: string;
  content: string;
  date: string;
  from: string;
  to: string;
}
```

## `SchoolSoft.NewsCategoryAndNews`

Category and news for the news.

### Interface Structure

```ts
export interface NewsCategoryAndNews {
  category: string;
  news: NewsKeys[];
}
```

## `SchoolSoft.News`

The news interface for the `<SchoolSoft>.getNews()` function.

### Interface Structure

```ts
export interface News {
  [index: number]: NewsCategoryAndNews;
}
```

### Structure Response

```ts
[{
  category,
  news: [{
    heading,
    content,
    date,
    from,
    to
  }]
}]
```

## `SchoolSoft.AssignmentKeys`

Keys for the `SchoolSoft.Assignments` interface.

### Interface Structure

```ts
export interface AssignmentKeys {
  heading: string;
  content: string;
  date: string;
  lesson: string;
  teacher: string;
  type: string;
  id: number;
}
```

## `SchoolSoft.Assignments`

The assignments interface for the `<SchoolSoft>.getAssignments()` function.

### Interface Structure

```ts
export interface Assignments {
  upcoming: AssignmentKeys[];
  old: AssignmentKeys[];
}
```

### Structure Response

```ts
{
  upcoming: [{
    heading,
    content,
    date,
    lesson,
    teacher,
    type,
    id
  }],
  old: [{
    heading,
    content,
    date,
    lesson,
    teacher,
    type,
    id
  }]
}
```

## `SchoolSoft.ResultKeys`

The keys for the `SchoolSoft.Results` interface.

### Interface Structure

```ts
export interface ResultKeys {
  heading: string;
  comment: string;
  description: string;
  date: string;
  lesson: string;
  teacher: string;
  type: string;
  id: number;
}
```

## `SchoolSoft.Results`

The results interface for the `<SchoolSoft>.getResults()` function.

### Interface Structure

```ts
export interface Results {
  new: ResultKeys[];
  old: ResultKeys[];
}
```

### Structure Response

```ts
{
  new: [{
    heading,
    comment,
    description,
    date,
    lesson,
    teacher,
    type,
    id
  }],
  old: [{
    heading,
    comment,
    description,
    date,
    lesson,
    teacher,
    type,
    id
  }]
}
```

## `SchoolSoft.WeeklyPlanningKeys`

Keys for the `SchoolSoft.WeeklyPlanning` interface.

### Interface Structure

```ts
export interface WeeklyPlanningKeys {
  week: number;
  duration: string;
  content: string;
}
```

## `SchoolSoft.WeeklyPlanningSubjectAndPlanning`

Subject and planning for the weekly planning.

### Interface Structure

```ts
export interface WeeklyPlanningSubjectAndPlanning {
  subject: string;
  planning: WeeklyPlanningKeys[];
}
```

## `SchoolSoft.WeeklyPlanning`

The weekly planning interface for the `<SchoolSoft>.getWeeklyPlanning()` function.

### Interface Structure

```ts
export interface WeeklyPlanning {
  [index: number]: WeeklyPlanningSubjectAndPlanning;
}
```

### Structure Response

```ts
[{
  subject,
  planning: [{
    week,
    duration,
    content
  }]
}]
```