# Звіт виконаного завдання

## Підготовка проекта та середовища

Ініціалізація Node.js проекту:

```bash
npm init -y
Wrote to D:\study\course3\software_engeneering\secure-api-lab\package.json:

{
  "name": "secure-api-lab",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

Встановлення Express:

```bash
npm install express

added 68 packages, and audited 69 packages in 13s

16 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

Створення **server.js** у корні проекту:

```js
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
    res.send('Hello World! The server is running.');
});

app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
```

Запуск сервера:

```bash
node server.js
Server is running on http://localhost:3000
```

Перейдемо за посиланням та отримаємо наступне:

![img.png](img/img.png)

Збереження результатів у Git:

```bash
git add .
git commit -m "feat: Initial server setup"
git push origin main
```

## Реалізація базового API та даних

Створення **data.js**:

```js
const users = [
    {
        login: 'user1',
        password: 'password123',
        role: 'user',
    },
    {
        login: 'admin1',
        password: 'password123',
        role: 'admin',
    },
];

const documents = [
    {
        id: 1,
        title: 'Company Policy v1.0',
        content: 'All employees must adhere to the company policy.',
    },
    {
        id: 2,
        title: 'Onboarding Guide for New Hires',
        content: 'Welcome to our company! Here are the first steps...',
    },
];

const employees = [
    {
        id: 101,
        name: 'John Doe',
        position: 'Lead Developer',
    },
    {
        id: 102,
        name: 'Jane Smith',
        position: 'Project Manager',
    },
];

module.exports = {
    users,
    documents,
    employees,
};
```

Оновлення **server.js**:

```js
const express = require('express');

const { documents, employees } = require('./data');
const app = express();
const PORT = 3000;

app.use(express.json());

app.get('/documents', (req, res) => {
    res.status(200).json(documents);
});

app.post('/documents', (req, res) => {

    const newDocument = req.body;

    newDocument.id = Date.now();
    documents.push(newDocument);
    res.status(201).json(newDocument);
});

app.get('/employees', (req, res) => {
    res.status(200).json(employees);
});

app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
```

Запуск серверу:

```bash
node server.js
```

Перевіремо роботу серверу завдяки Postman:

![img.png](img/img2.png)

![img.png](img/img3.png)

![img.png](img/img4.png)

![img.png](img/img5.png)

Збереження результатів у Git:

```bash
git add .
git commit -m "feat: Implement basic API endpoints and in-memory data"
git push origin main
```