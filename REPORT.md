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