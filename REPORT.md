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

## Реалізація безпеки (Аутентифікація та Авторизація)

Оновлення **server.js**:

```js
const express = require('express');

const app = express();
const PORT = 3000;

const { users, documents, employees } = require('./data');

// --- MIDDLEWARE ---
const authMiddleware = (req, res, next) => {
    const login = req.headers['x-login'];
    const password = req.headers['x-password'];

    const user = users.find(u => u.login === login && u.password === password);
    if (!user) {
        return res.status(401).json({ message: 'Authentication failed. Please provide valid credentials in headers X-Login and X-Password.' });
    }

    req.user = user;

    next();
};

const adminOnlyMiddleware = (req, res, next) => {
    if (!req.user || req.user.role !== 'admin') {
        return res.status(403).json({ message: 'Access denied. Admin role required.' });
    }

    next();
};

// --- ROUTES FOR RESOURCES  ---
app.get('/documents', authMiddleware, (req, res) => {
    res.status(200).json(documents);
});

app.post('/documents', authMiddleware, (req, res) => {
    const newDocument = req.body;
    newDocument.id = Date.now();
    documents.push(newDocument);
    res.status(201).json(newDocument);
});

app.get('/employees', authMiddleware, adminOnlyMiddleware, (req, res) => {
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

Сценарій 1 (Немає доступу):

![img.png](img/img6.png)

Сценарій 2 (Доступ для user):

![img.png](img/img7.png)

Сценарій 3 (Заборона доступу для **user**):

![img.png](img/img8.png)

Сценарій 4 (Доступ для **admin**):

![img.png](img/img9.png)

Збереження результатів у Git:

```bash
git add .
git commit -m "feat: Implement authentication and authorization middleware"
git push origin main
```

## Реалізація логування

Оновлення **server.js**:

```js
const express = require('express');
const crypto = require('crypto');

const app = express();
const PORT = 3000;

const { users, documents, employees } = require('./data');

// --- MIDDLEWARE ---
const loggingMiddleware = (req, res, next) => {
    const transactionId = crypto.randomUUID();
    const beginTimestamp = new Date().toISOString();
    const method = req.method;
    const url = req.url;

    console.log(`[${transactionId}] [${beginTimestamp}] ${method} ${url}`);

    next();

    const endTimestamp = new Date().toISOString();
    const statusCode = res.statusCode;
    const statusMessage = res.statusMessage;

    console.log(`[${transactionId}] [${endTimestamp}] Response status ${statusCode}: ${statusMessage}`);
};

const authMiddleware = (req, res, next) => {
    const login = req.headers['x-login'];
    const password = req.headers['x-password'];

    const user = users.find(u => u.login === login && u.password === password);
    if (!user) {
        return res.status(401).json({ message: 'Authentication failed. Please provide valid credentials in headers X-Login and X-Password.' });
    }

    req.user = user;

    next();
};

const adminOnlyMiddleware = (req, res, next) => {
    if (!req.user || req.user.role !== 'admin') {
        return res.status(403).json({ message: 'Access denied. Admin role required.' });
    }

    next();
};

app.use(express.json());
app.use(loggingMiddleware);

// --- ROUTES FOR RESOURCES  ---
app.get('/documents', authMiddleware, (req, res) => {
    res.status(200).json(documents);
});

app.post('/documents', authMiddleware, (req, res) => {
    const newDocument = req.body;
    newDocument.id = Date.now();
    documents.push(newDocument);
    res.status(201).json(newDocument);
});

app.get('/employees', authMiddleware, adminOnlyMiddleware, (req, res) => {
    res.status(200).json(employees);
});

app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
```

Я додатково додав логування статусу відповіді та transactionId, за яким можна зрозуміти до якого запиту 
яка відповідь

Запуск серверу:

```bash
node server.js
```

Виконаємо запити GET /documents (з не аутентифікованим користувачем). Отримаємо наступні лог:

```text
[25a21db6-e833-4775-b6eb-71a36e4cad4b] [2025-09-23T07:18:07.980Z] GET /documents
[25a21db6-e833-4775-b6eb-71a36e4cad4b] [2025-09-23T07:18:07.984Z] Response status 401: Unauthorized
```

Виконаємо запити GET /documents (з аутентифікованим користувачем). Отримаємо наступні лог:

```text
[128775bd-32c0-4095-80bc-a5e4301fadf1] [2025-09-23T07:18:59.898Z] GET /documents
[128775bd-32c0-4095-80bc-a5e4301fadf1] [2025-09-23T07:18:59.899Z] Response status 200: OK
```

Збереження результатів у Git:

```bash
git add .
git commit -m "feat: Implement request logging middleware"
git push origin main
```

## Комплексне тестування

### Доопрацювання сервера для повноцінного тестування

Оновлення **server.js**:

```js
const express = require('express');
const crypto = require('crypto');

const app = express();
const PORT = 3000;

const { users, documents, employees } = require('./data');

// --- MIDDLEWARE ---
const loggingMiddleware = (req, res, next) => {
    const transactionId = crypto.randomUUID();
    const beginTimestamp = new Date().toISOString();
    const method = req.method;
    const url = req.url;

    console.log(`[${transactionId}] [${beginTimestamp}] ${method} ${url}`);

    next();

    const endTimestamp = new Date().toISOString();
    const statusCode = res.statusCode;
    const statusMessage = res.statusMessage;

    console.log(`[${transactionId}] [${endTimestamp}] Response status ${statusCode}: ${statusMessage}`);
};

const authMiddleware = (req, res, next) => {
    const login = req.headers['x-login'];
    const password = req.headers['x-password'];

    const user = users.find(u => u.login === login && u.password === password);
    if (!user) {
        return res.status(401).json({ message: 'Authentication failed. Please provide valid credentials in headers X-Login and X-Password.' });
    }

    req.user = user;

    next();
};

const adminOnlyMiddleware = (req, res, next) => {
    if (!req.user || req.user.role !== 'admin') {
        return res.status(403).json({ message: 'Access denied. Admin role required.' });
    }

    next();
};

app.use(express.json());
app.use(loggingMiddleware);

// --- ROUTES FOR RESOURCES  ---
app.get('/documents', authMiddleware, (req, res) => {
    res.status(200).json(documents);
});

app.post('/documents', authMiddleware, (req, res) => {
    const { title, content } = req.body;

    if (!title || !content) {
        return res.status(400).json({ message: 'Bad Request. Fields "title" and "content" are required.' });
    }

    const newDocument = {
        id: Date.now(),
        title,
        content,
    };

    documents.push(newDocument);
    res.status(201).json(newDocument);
});

app.delete('/documents/:id', authMiddleware, (req, res) => {
    const documentId = parseInt(req.params.id);
    const documentIndex = documents.findIndex(doc => doc.id === documentId);

    if (documentIndex === -1) {
        return res.status(404).json({ message: 'Document not found' });
    }

    documents.splice(documentIndex, 1);

    res.status(204).send();
});


app.get('/employees', authMiddleware, adminOnlyMiddleware, (req, res) => {
    res.status(200).json(employees);
});

app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
```

### Проведення тестів

Запуск сервера:

```bash
node server.js
```

#### Тестування з рядка браузера

Перевірка *http://localhost:3000/documents*:

![img.png](img/img10.png)

![img.png](img/img11.png)

#### Тестування за допомогою Postman

![img.png](img/img12.png)

![img.png](img/img13.png)

![img.png](img/img14.png)

![img.png](img/img15.png)

![img.png](img/img16.png)

![img.png](img/img17.png)

![img.png](img/img18.png)

![img.png](img/img19.png)

#### Тестування за допомогою Node.js скрипта

Створення **test-client.js**:

```js
const BASE_URL = 'http://localhost:3000';

const userCredentials = {
    'X-Login': 'user1',
    'X-Password': 'password123',
};

const adminCredentials = {
    'X-Login': 'admin1',
    'X-Password': 'password123',
};

const runTests = async () => {
    console.log('--- Running API Tests ---');
    console.log('\n[TEST 1] Getting documents as a user...');

    try {
        const response = await fetch(`${BASE_URL}/documents`, {
            method: 'GET',
            headers: userCredentials,
        });

        const data = await response.json();

        console.log('Status:', response.status);
        console.log('Data:', data);
    } catch (error) {
        console.error('Error:', error.message);
    }

    console.log('\n[TEST 2] Trying to get employees as a user...');

    try {
        const response = await fetch(`${BASE_URL}/employees`, {
            method: 'GET',
            headers: userCredentials,
        });

        const data = await response.json();
        console.log('Status:', response.status); // Очікуємо 403
        console.log('Data:', data);
    } catch (error) {
        console.error('Error:', error.message);
    }

    console.log('\n[TEST 3] Getting employees as an admin...');

    try {
        const response = await fetch(`${BASE_URL}/employees`, {
            method: 'GET',
            headers: adminCredentials,
        });

        const data = await response.json();
        console.log('Status:', response.status);

        console.log('Data:', data);
    } catch (error) {
        console.error('Error:', error.message);
    }

    console.log('\n--- Tests finished ---');
};

runTests();
```

Запуск тестів:

```bash
node test-client.js
```

Результати тестів:

```bash
--- Running API Tests ---

[TEST 1] Getting documents as a user...
Status: 200
Data: [
  {
    id: 1,
    title: 'Company Policy v1.0',
    content: 'All employees must adhere to the company policy.'
  },
  {
    id: 2,
    title: 'Onboarding Guide for New Hires',
    content: 'Welcome to our company! Here are the first steps...'
  }
]

[TEST 2] Trying to get employees as a user...
Status: 403
Data: { message: 'Access denied. Admin role required.' }

[TEST 3] Getting employees as an admin...
Status: 200
Data: [
  { id: 101, name: 'John Doe', position: 'Lead Developer' },
  { id: 102, name: 'Jane Smith', position: 'Project Manager' }
]

--- Tests finished ---
```

### Збереження результатів у Git

```bash
git add .
git commit -m "feat: Complete final testing of the API"
git push origin main
```