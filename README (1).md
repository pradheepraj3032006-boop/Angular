# Course Testing Project — Angular Unit Tests

This bundle contains the reference source files plus the completed spec files
for the two tasks:

```
src/app/
├── course-card/
│   ├── course-card.component.ts        # Task 1 source (Input/Output/ngOnChanges)
│   ├── course-card.component.html
│   └── course-card.component.spec.ts    # Task 1 — 5 tests (steps 101-105)
├── services/
│   ├── course.service.ts                # Task 2 source (getCourses via HttpClient)
│   └── course.service.spec.ts           # Task 2A — HttpClientTestingModule tests (106-108)
├── store/
│   └── course.selectors.ts              # NgRx feature state + selectors
└── course-list/
    ├── course-list.component.ts         # Task 2 source (NgRx store-connected)
    ├── course-list.component.html
    └── course-list.component.spec.ts    # Task 2B — MockStore tests (109-110)
```

## How this maps to your existing project

If you already have `CourseCardComponent` / `course.service.ts` in your repo
with slightly different property names, just copy the **`.spec.ts`** files in
and adjust the selectors/mock shapes to match your real code — the `.ts` /
`.html` files here are reference implementations so the specs have something
concrete to compile against.

## Running the tests

```bash
ng test
```

You should see all 9 tests pass:
- 5 in `course-card.component.spec.ts`
- 2 in `course.service.spec.ts`
- 2 (+1 creation test) in `course-list.component.spec.ts`

## Uploading this to GitHub

I don't have network access from this sandbox, so I can't push on your
behalf — but here's exactly what to run once you've copied these files into
your local Angular project:

```bash
# from the root of your Angular project
git checkout -b feature/course-card-tests

# copy the files from this download into the matching paths, then:
git add src/app/course-card src/app/services src/app/store src/app/course-list
git commit -m "Add unit tests for CourseCardComponent, CourseService, and CourseListComponent"
git push -u origin feature/course-card-tests
```

Then open GitHub and create a pull request from `feature/course-card-tests`
into your main branch.

If this is a brand-new repo instead of adding to an existing one:

```bash
git init
git add .
git commit -m "Initial commit: Angular course testing exercises"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
