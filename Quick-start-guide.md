# Getting started

This guide will help you get started with [mockapi.io](https://mockapi.io) by building APIs for a simple Todo app. It will also go over some of the key concepts.

## Create a project
Let's add our first project and call it **Todo app**.
![Project form](assets/project_form.png)

Each project gets its own unique base URL that all endpoints under it will share.

![Example URL](assets/url.png)

## Create a resource
Next, you'll need to add endpoints to your project. In mockapi.io, this is achieved by creating a Resource.

![Resource form](assets/resource_form.png)

A resource refers to a specific data entity that can be accessed and manipulated through the API.
For our Todo app, let's call it **tasks**. Add  `title`, and `completed` fields under Resource schema. The following endpoints will be generated:

|Method|URL|Payload|Response|Description|
|-|-|-|-|-|
|GET|`/tasks`||Task[]|Get a list of tasks|
|GET|`/tasks/{taskId}`||Task|Get a task by ID|
|POST|`/tasks`|Task|Task|Create a new task|
|PUT|`/tasks/{taskId}`|Task|Task|Update a task|
|Patch|`/tasks/{taskId}`|Task|Task|Update a task|
|Delete|`/tasks/{taskId}`||Task|Delete a task|

## Generating data
For each field in the Resource schema you can specify a Faker.js generator function. Let's update **tasks** resource with the following generators:
- `title` -> `lorem.sentences`
- `completed` -> `datatype.boolean`

![This is an image](assets/resource_edit.png)

Now, the only thing left is to let mockapi.io generate the data for you. On the main project view, hover over gray rectangle under `tasks` label (you should see a tooltip with number of records to be generated) and click on it!

![Generate data](assets/generate_data.png)

You should now have mock data to work with! To check what was generated, click on Data button. This will bring up a modal window where you can inspect and manually update any record you want.

![Data](assets/data_form.png)

## Code examples
Now to the fun part - using our new APIs! Following examples are written in Javascript. Couple things to note here is (1) mockapi.io expects `content-type:application/json` header, (2) data should be sent as a JSON inside request body.

**1. Get tasks**
```javascript
fetch('https://PROJECT_TOKEN.mockapi.io/tasks', {
  method: 'GET',
  headers: {'content-type':'application/json'},
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(tasks => {
  // Do something with the list of tasks
}).catch(error => {
  // handle error
})
```
**2. Create a new task**
```javascript
const newTask = {
  content: 'Check out mockapi.io',
  completed: false,
};

fetch('https://PROJECT_TOKEN.mockapi.io/tasks', {
  method: 'POST',
  headers: {'content-type':'application/json'},
  // Send your data in the request body as JSON
  body: JSON.stringify(newTask)
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(task => {
  // do something with the new task
}).catch(error => {
  // handle error
})
```
**3. Mark tasks completed**
```javascript

fetch('https://PROJECT_TOKEN.mockapi.io/tasks/1', {
  method: 'PUT', // or PATCH
  headers: {'content-type':'application/json'},
  body: JSON.stringify({completed: true})
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(task => {
  // Do something with updated task
}).catch(error => {
  // handle error
})
```

**4. Delete tasks**
```javascript

fetch('https://<PROJECT_TOKEN.mockapi.io/tasks/1', {
  method: 'DELETE',
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(task => {
  // Do something with deleted task
}).catch(error => {
  // handle error
})
```

## Filtering
Suppose we want to only get tasks that are not completed. Fortunatelly, [mockapi.io](https://mockapi.io) supports filtering out of the box via search parameters.

```javascript
const url = new URL('https://PROJECT_TOKEN.mockapi.io/tasks');
url.searchParams.append('completed', false); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false

fetch(url, {
  method: 'GET',
  headers: {'content-type':'application/json'},
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(tasks => {
  // mockapi returns only incomplete tasks
}).catch(error => {
  // handle error
})
```

## Pagination
We almost never want to fetch all tasks from the database, instead, we'll get the first 10 and paginate the rest. Again [mockapi.io](https://mockapi.io) utilizes search params for this. Here is a code example to get the first 10 tasks:

```javascript
const url = new URL('https://PROJECT_TOKEN.mockapi.io/tasks');
url.searchParams.append('completed', false); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false
url.searchParams.append('page', 1); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false&page=1
url.searchParams.append('limit', 10); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false&page=1&limit=10

fetch(url, {
  method: 'GET',
  headers: {'content-type':'application/json'},
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(tasks => {
  // mockapi returns first 10 tasks that are not completed
}).catch(error => {
  // handle error
})
```

## Relations between resources
[mockapi.io](https://mockapi.io) allows to define relations between resources. These relations in turn are used to handle nested URLs. For example, if we have resources for **users** and **tasks**, we can define a relationship between them such that a user has many tasks. This will result in the following endpoints being generated:

|Method|URL|Payload|Response|Description|
|-|-|-|-|-|
|GET|`/users`||User[]|Get a list of users|
|GET|`/users/{userId}`||User|Get a user by ID|
|POST|`/users`|User|User|Create a new user|
|PUT (or PATCH)|`/users/{userId}`|User|User|Update a user|
|Delete|`/users/{userId}`||User|Delete a user|
|GET|`/users/{userId}/tasks`||Task[]|Get a list of tasks for a user|
|GET|`/users/{userId}/tasks/{taskId}`||Task|Get a task by ID|
|POST|`/users/{userId}/tasks`|Task|Task|Create a new task for a user|
|PUT (or PATCH)|`/users/{userId}/tasks/{taskId}`|Task|Task|Update a task for a user|
|Delete|`/users/{userId}/tasks/{taskId}`||Task|Delete a task|# Getting started

This guide will help you get started with [mockapi.io](https://mockapi.io) by building APIs for a simple Todo app. It will also go over some of the key concepts.

## Create a project
Let's add our first project and call it **Todo app**.
![Project form](assets/project_form.png)

Each project gets its own unique base URL that all endpoints under it will share.

![Example URL](assets/url.png)

## Create a resource
Next, you'll need to add endpoints to your project. In mockapi.io, this is achieved by creating a Resource.

![Resource form](assets/resource_form.png)

A resource refers to a specific data entity that can be accessed and manipulated through the API.
For our Todo app, let's call it **tasks**. Add  `title`, and `completed` fields under Resource schema. The following endpoints will be generated:

|Method|URL|Payload|Response|Description|
|-|-|-|-|-|
|GET|`/tasks`||Task[]|Get a list of tasks|
|GET|`/tasks/{taskId}`||Task|Get a task by ID|
|POST|`/tasks`|Task|Task|Create a new task|
|PUT|`/tasks/{taskId}`|Task|Task|Update a task|
|Patch|`/tasks/{taskId}`|Task|Task|Update a task|
|Delete|`/tasks/{taskId}`||Task|Delete a task|

## Generating data
For each field in the Resource schema you can specify a Faker.js generator function. Let's update **tasks** resource with the following generators:
- `title` -> `lorem.sentences`
- `completed` -> `datatype.boolean`

![This is an image](assets/resource_edit.png)

Now, the only thing left is to let mockapi.io generate the data for you. On the main project view, hover over gray rectangle under `tasks` label (you should see a tooltip with number of records to be generated) and click on it!

![Generate data](assets/generate_data.png)

You should now have mock data to work with! To check what was generated, click on Data button. This will bring up a modal window where you can inspect and manually update any record you want.

![Data](assets/data_form.png)

## Code examples
Now to the fun part - using our new APIs! Following examples are written in Javascript. Couple things to note here is (1) mockapi.io expects `content-type:application/json` header, (2) data should be sent as a JSON inside request body.

**1. Get tasks**
```javascript
fetch('https://PROJECT_TOKEN.mockapi.io/tasks', {
  method: 'GET',
  headers: {'content-type':'application/json'},
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(tasks => {
  // Do something with the list of tasks
}).catch(error => {
  // handle error
})
```
**2. Create a new task**
```javascript
const newTask = {
  content: 'Check out mockapi.io',
  completed: false,
};

fetch('https://PROJECT_TOKEN.mockapi.io/tasks', {
  method: 'POST',
  headers: {'content-type':'application/json'},
  // Send your data in the request body as JSON
  body: JSON.stringify(newTask)
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(task => {
  // do something with the new task
}).catch(error => {
  // handle error
})
```
**3. Mark tasks completed**
```javascript

fetch('https://PROJECT_TOKEN.mockapi.io/tasks/1', {
  method: 'PUT', // or PATCH
  headers: {'content-type':'application/json'},
  body: JSON.stringify({completed: true})
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(task => {
  // Do something with updated task
}).catch(error => {
  // handle error
})
```

**4. Delete tasks**
```javascript

fetch('https://<PROJECT_TOKEN.mockapi.io/tasks/1', {
  method: 'DELETE',
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(task => {
  // Do something with deleted task
}).catch(error => {
  // handle error
})
```

## Filtering
Suppose we want to only get tasks that are not completed. Fortunatelly, [mockapi.io](https://mockapi.io) supports filtering out of the box via search parameters.

```javascript
const url = new URL('https://PROJECT_TOKEN.mockapi.io/tasks');
url.searchParams.append('completed', false); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false

fetch(url, {
  method: 'GET',
  headers: {'content-type':'application/json'},
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(tasks => {
  // mockapi returns only incomplete tasks
}).catch(error => {
  // handle error
})
```

## Pagination
We almost never want to fetch all tasks from the database, instead, we'll get the first 10 and paginate the rest. Again [mockapi.io](https://mockapi.io) utilizes search params for this. Here is a code example to get the first 10 tasks:

```javascript
const url = new URL('https://PROJECT_TOKEN.mockapi.io/tasks');
url.searchParams.append('completed', false); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false
url.searchParams.append('page', 1); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false&page=1
url.searchParams.append('limit', 10); //https://PROJECT_TOKEN.mockapi.io/tasks?completed=false&page=1&limit=10

fetch(url, {
  method: 'GET',
  headers: {'content-type':'application/json'},
}).then(res => {
  if (res.ok) {
      return res.json();
  }
  // handle error
}).then(tasks => {
  // mockapi returns first 10 tasks that are not completed
}).catch(error => {
  // handle error
})
```

## Relations between resources
[mockapi.io](https://mockapi.io) allows to define relations between resources. These relations in turn are used to handle nested URLs. For example, if we have resources for **users** and **tasks**, we can define a relationship between them such that a user has many tasks. This will result in the following endpoints being generated:

|Method|URL|Payload|Response|Description|
|-|-|-|-|-|
|GET|`/users`||User[]|Get a list of users|
|GET|`/users/{userId}`||User|Get a user by ID|
|POST|`/users`|User|User|Create a new user|
|PUT (or PATCH)|`/users/{userId}`|User|User|Update a user|
|Delete|`/users/{userId}`||User|Delete a user|
|GET|`/users/{userId}/tasks`||Task[]|Get a list of tasks for a user|
|GET|`/users/{userId}/tasks/{taskId}`||Task|Get a task by ID|
|POST|`/users/{userId}/tasks`|Task|Task|Create a new task for a user|
|PUT (or PATCH)|`/users/{userId}/tasks/{taskId}`|Task|Task|Update a task for a user|
|Delete|`/users/{userId}/tasks/{taskId}`||Task|Delete a task|