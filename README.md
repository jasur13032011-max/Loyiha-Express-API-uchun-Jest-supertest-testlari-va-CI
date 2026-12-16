# Loyiha-Express-API-uchun-Jest-supertest-testlari-va-CI
Barcha 7 ta talabga to‘liq javob beradigan tayyor Node.js/Express loyiha tuzilmasi, kodlari, Jest + Supertest testlari va GitHub Actions CI konfiguratsiyasi quyida keltirilgan.

### Loyiha tuzilmasi

```text
express-api-testing/
├── .github/
│   └── workflows/
│       └── test.yml
├── src/
│   ├── data/
│   │   └── tasks.repo.js
│   ├── middleware/
│   │   └── auth.middleware.js
│   ├── utils/
│   │   └── validator.js
│   ├── app.js
│   └── server.js
├── tests/
│   ├── tasks.routes.test.js
│   └── validator.unit.test.js
└── package.json

```

---

### 1. `package.json` (Skriptlar va 80% coverage chegarasi)

```json
{
  "name": "express-api-testing",
  "version": "1.0.0",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "test": "jest",
    "test:coverage": "jest --coverage"
  },
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "jest": "^29.7.0",
    "supertest": "^7.0.0"
  },
  "jest": {
    "testEnvironment": "node",
    "collectCoverageFrom": [
      "src/**/*.js",
      "!src/server.js"
    ],
    "coverageThreshold": {
      "global": {
        "lines": 80,
        "statements": 80,
        "functions": 80,
        "branches": 70
      }
    }
  }
}

```

---

### 2. Ilova qatlamlari (`src/`)

**`src/utils/validator.js`** (Unit test uchun yordamchi funksiya)

```javascript
function validateTaskInput(title, priority) {
  const allowedPriorities = ['low', 'medium', 'high'];

  if (!title || typeof title !== 'string' || title.trim().length < 3) {
    return { valid: false, message: 'Sarlavha kamida 3 ta belgidan iborat bo‘lishi kerak' };
  }

  if (priority && !allowedPriorities.includes(priority)) {
    return { valid: false, message: 'Noto‘g‘ri muhimlik darajasi (low, medium, high)' };
  }

  return { valid: true };
}

module.exports = { validateTaskInput };

```

**`src/data/tasks.repo.js`** (Ma'lumotlar qatlami — testda `jest.mock` orqali almashtiriladi)

```javascript
let tasks = [
  { id: '1', title: 'Express kursini tugatish', priority: 'high', ownerId: 'user-1' },
  { id: '2', title: 'Testlarni yozish', priority: 'medium', ownerId: 'user-2' }
];

async function getAllTasks() {
  return tasks;
}

async function getTaskById(id) {
  return tasks.find((t) => t.id === id) || null;
}

async function createTask({ title, priority = 'medium', ownerId }) {
  const newTask = {
    id: String(Date.now()),
    title: title.trim(),
    priority,
    ownerId
  };
  tasks.push(newTask);
  return newTask;
}

async function deleteTask(id) {
  const index = tasks.findIndex((t) => t.id === id);
  if (index === -1) return false;
  tasks.splice(index, 1);
  return true;
}

module.exports = {
  getAllTasks,
  getTaskById,
  createTask,
  deleteTask
};

```

**`src/middleware/auth.middleware.js`** (Autentifikatsiya tekshiruvi)

```javascript
// Testlash uchun sodda token formati: "Bearer user-1"
function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Token taqdim etilmagan' });
  }

  const token = authHeader.split(' ')[1];
  if (!token) {
    return res.status(401).json({ error: 'Yaroqsiz token' });
  }

  req.user = { id: token };
  next();
}

module.exports = authMiddleware;

```

**`src/app.js`** (Faqat Express ilovasini sozlaydi va eksport qiladi — port tinglamaydi)

```javascript
const express = require('express');
const tasksRepo = require('./data/tasks.repo');
const authMiddleware = require('./middleware/auth.middleware');
const { validateTaskInput } = require('./utils/validator');

const app = express();
app.use(express.json());

// Barcha vazifalarni olish
app.get('/api/tasks', async (req, res, next) => {
  try {
    const tasks = await tasksRepo.getAllTasks();
    res.status(200).json(tasks);
  } catch (err) {
    next(err);
  }
});

// Bitta vazifani ID bo'yicha olish
app.get('/api/tasks/:id', async (req, res, next) => {
  try {
    const task = await tasksRepo.getTaskById(req.params.id);
    if (!task) {
      return res.status(404).json({ error: 'Vazifa topilmadi' });
    }
    res.status(200).json(task);
  } catch (err) {
    next(err);
  }
});

// Yangi vazifa yaratish (himoyalangan)
app.post('/api/tasks', authMiddleware, async (req, res, next) => {
  try {
    const { title, priority } = req.body;
    const validation = validateTaskInput(title, priority);

    if (!validation.valid) {
      return res.status(400).json({ error: validation.message });
    }

    const created = await tasksRepo.createTask({
      title,
      priority,
      ownerId: req.user.id
    });

    res.status(201).json(created);
  } catch (err) {
    next(err);
  }
});

// Vazifani o'chirish (himoyalangan va egasini tekshiradi)
app.delete('/api/tasks/:id', authMiddleware, async (req, res, next) => {
  try {
    const task = await tasksRepo.getTaskById(req.params.id);
    if (!task) {
      return res.status(404).json({ error: 'Vazifa topilmadi' });
    }

    if (task.ownerId !== req.user.id) {
      return res.status(403).json({ error: 'Boshqa foydalanuvchi yozuvini o‘chirish taqiqlangan' });
    }

    await tasksRepo.deleteTask(req.params.id);
    res.status(204).send();
  } catch (err) {
    next(err);
  }
});

// Umumiy xatolarni ushlash middleware'i (500 holatlari uchun)
app.use((err, req, res, next) => {
  res.status(500).json({ error: 'Serverda ichki xatolik yuz berdi' });
});

module.exports = app;

```

**`src/server.js`** (Faqat serverni ishga tushiradi)

```javascript
const app = require('./app');

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server ${PORT}-portda ishga tushdi`);
});

```

---

### 3. Avtomatik testlar (`tests/`)

**`tests/validator.unit.test.js`** (`test.each` bilan parametrlashtirilgan unit test)

```javascript
const { validateTaskInput } = require('../src/utils/validator');

describe('validateTaskInput unit testlari', () => {
  test.each([
    ['API yozish', 'high', true],
    ['Test', undefined, true],
    ['', 'low', false],
    ['ab', 'medium', false],
    [12345, 'high', false],
    ['To‘g‘ri sarlavha', 'urgent', false]
  ])(
    'title="%s", priority="%s" bo‘lganda valid=%s qaytishi kerak',
    (title, priority, expectedValid) => {
      const result = validateTaskInput(title, priority);
      expect(result.valid).toBe(expectedValid);
    }
  );
});

```

**`tests/tasks.routes.test.js`** (Supertest route testlari, himoyalangan route'lar va `jest.mock` bilan 500 xato testi)

```javascript
const request = require('supertest');
const app = require('../src/app');
const tasksRepo = require('../src/data/tasks.repo');

// Ma'lumotlar qatlamini mock qilamiz
jest.mock('../src/data/tasks.repo');

describe('Tasks API integratsion testlari', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  // 1. Muvaffaqiyatli GET (200)
  test('GET /api/tasks — barcha vazifalarni 200 status bilan qaytaradi', async () => {
    const mockTasks = [
      { id: '1', title: 'Vazifa 1', priority: 'high', ownerId: 'user-1' }
    ];
    tasksRepo.getAllTasks.mockResolvedValue(mockTasks);

    const res = await request(app).get('/api/tasks');

    expect(res.status).toBe(200);
    expect(res.body).toEqual(mockTasks);
    expect(tasksRepo.getAllTasks).toHaveBeenCalledTimes(1);
  });

  // 2. Muvaffaqiyatli GET :id (200)
  test('GET /api/tasks/:id — mavjud vazifani 200 status bilan qaytaradi', async () => {
    const task = { id: '1', title: 'Vazifa 1', priority: 'high', ownerId: 'user-1' };
    tasksRepo.getTaskById.mockResolvedValue(task);

    const res = await request(app).get('/api/tasks/1');

    expect(res.status).toBe(200);
    expect(res.body.title).toBe('Vazifa 1');
  });

  // 3. Topilmagan yozuv (404)
  test('GET /api/tasks/:id — mavjud bo‘lmagan ID uchun 404 qaytaradi', async () => {
    tasksRepo.getTaskById.mockResolvedValue(null);

    const res = await request(app).get('/api/tasks/999');

    expect(res.status).toBe(404);
    expect(res.body).toHaveProperty('error');
  });

  // 4. Muvaffaqiyatli POST (201)
  test('POST /api/tasks — yaroqli token va ma’lumot bilan 201 qaytaradi', async () => {
    const createdTask = {
      id: '10',
      title: 'Yangi vazifa',
      priority: 'high',
      ownerId: 'user-1'
    };
    tasksRepo.createTask.mockResolvedValue(createdTask);

    const res = await request(app)
      .post('/api/tasks')
      .set('Authorization', 'Bearer user-1')
      .send({ title: 'Yangi vazifa', priority: 'high' });

    expect(res.status).toBe(201);
    expect(res.body).toEqual(createdTask);
  });

  // 5. Noto'g'ri kiritilgan ma'lumot (400)
  test('POST /api/tasks — qisqa sarlavha yuborilganda 400 qaytaradi', async () => {
    const res = await request(app)
      .post('/api/tasks')
      .set('Authorization', 'Bearer user-1')
      .send({ title: 'ab' });

    expect(res.status).toBe(400);
    expect(tasksRepo.createTask).not.toHaveBeenCalled();
  });

  // 6. Himoyalangan route: tokensiz (401)
  test('POST /api/tasks — Authorization header bo‘lmasa 401 qaytaradi', async () => {
    const res = await request(app)
      .post('/api/tasks')
      .send({ title: 'Tokensiz urinish' });

    expect(res.status).toBe(401);
  });

  // 7. Himoyalangan route: boshqa foydalanuvchining yozuvi (403)
  test('DELETE /api/tasks/:id — boshqa foydalanuvchi yozuvini o‘chirishda 403 qaytaradi', async () => {
    tasksRepo.getTaskById.mockResolvedValue({
      id: '2',
      title: 'Begona vazifa',
      ownerId: 'user-2'
    });

    const res = await request(app)
      .delete('/api/tasks/2')
      .set('Authorization', 'Bearer user-1');

    expect(res.status).toBe(403);
    expect(tasksRepo.deleteTask).not.toHaveBeenCalled();
  });

  // 8. Himoyalangan route: o'z yozuvini muvaffaqiyatli o'chirish (204)
  test('DELETE /api/tasks/:id — egasi o‘chirganda 204 qaytaradi', async () => {
    tasksRepo.getTaskById.mockResolvedValue({
      id: '1',
      title: 'Mening vazifam',
      ownerId: 'user-1'
    });
    tasksRepo.deleteTask.mockResolvedValue(true);

    const res = await request(app)
      .delete('/api/tasks/1')
      .set('Authorization', 'Bearer user-1');

    expect(res.status).toBe(204);
  });

  // 9. Mock bilan 500 server xatosini tekshirish
  test('GET /api/tasks — ma’lumotlar bazasi xato berganda 500 qaytaradi', async () => {
    tasksRepo.getAllTasks.mockRejectedValue(new Error('DB ulanish xatosi'));

    const res = await request(app).get('/api/tasks');

    expect(res.status).toBe(500);
    expect(res.body).toEqual({ error: 'Serverda ichki xatolik yuz berdi' });
  });
});

```

---

### 4. GitHub Actions CI (`.github/workflows/test.yml`)

```yaml
name: Node.js CI Tests

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20.x]

    steps:
      - name: Kodni yuklab olish (Checkout)
        uses: actions/checkout@v4

      - name: Node.js ${{ matrix.node-version }} o‘rnatish
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Bog‘liqliklarni toza o‘rnatish
        run: npm ci

      - name: Testlar va coverage chegarasini tekshirish
        run: npm run test:coverage

```

---

### Ishga tushirish
Avvalgi Express loyihasiga **`bcryptjs`** (parollarni xeshlash va tekshirish) hamda **`jsonwebtoken`** (JWT token yaratish va tekshirish) yordamida haqiqiy autentifikatsiya hamda uning **Jest + Supertest** testlarini qo‘shamiz.

### 1. Paketlarni o‘rnatish

```bash
npm install jsonwebtoken bcryptjs

```

---

### 2. Foydalanuvchilar qatlami (`src/data/users.repo.js`)

Parollar xom matn (plain text) ko‘rinishida emas, balki `bcryptjs` orqali xeshlangan holda saqlanadi.

```javascript
const bcrypt = require('bcryptjs');

// Boshlang'ich test foydalanuvchisi (parol: "secret123")
const users = [
  {
    id: 'user-1',
    email: 'ali@example.com',
    passwordHash: bcrypt.hashSync('secret123', 10)
  }
];

async function findUserByEmail(email) {
  return users.find((u) => u.email === email.toLowerCase()) || null;
}

async function createUser({ email, password }) {
  const normalizedEmail = email.toLowerCase();
  const existing = await findUserByEmail(normalizedEmail);
  if (existing) {
    return null;
  }

  const passwordHash = await bcrypt.hash(password, 10);
  const newUser = {
    id: `user-${users.length + 1}`,
    email: normalizedEmail,
    passwordHash
  };
  users.push(newUser);
  return { id: newUser.id, email: newUser.email };
}

module.exports = {
  findUserByEmail,
  createUser
};

```

---

### 3. JWT Auth Middleware (`src/middleware/auth.middleware.js`)

Endi `Bearer <token>` ichidagi satr oddiy ID emas, balki `jwt.verify()` orqali tekshiriladigan imzolangan JWT hisoblanadi.

```javascript
const jwt = require('jsonwebtoken');

const JWT_SECRET = process.env.JWT_SECRET || 'dev-jwt-secret-key';

function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Token taqdim etilmagan' });
  }

  const token = authHeader.split(' ')[1];

  try {
    const payload = jwt.verify(token, JWT_SECRET, { algorithms: ['HS256'] });
    req.user = { id: payload.sub, email: payload.email };
    return next();
  } catch (err) {
    return res.status(401).json({ error: 'Yaroqsiz yoki muddati o‘tgan token' });
  }
}

module.exports = authMiddleware;

```

---

### 4. Auth Router va `src/app.js` yangilanishi

**`src/routes/auth.routes.js`** — ro‘yxatdan o‘tish (`POST /api/auth/register`) va tizimga kirish (`POST /api/auth/login`):

```javascript
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const usersRepo = require('../data/users.repo');

const router = express.Router();
const JWT_SECRET = process.env.JWT_SECRET || 'dev-jwt-secret-key';

router.post('/register', async (req, res, next) => {
  try {
    const { email, password } = req.body;

    if (!email || !password || String(password).length < 6) {
      return res.status(400).json({ error: 'Email va kamida 6 belgili parol kiriting' });
    }

    const createdUser = await usersRepo.createUser({ email, password });
    if (!createdUser) {
      return res.status(409).json({ error: 'Bu email allaqachon ro‘yxatdan o‘tgan' });
    }

    return res.status(201).json(createdUser);
  } catch (err) {
    return next(err);
  }
});

router.post('/login', async (req, res, next) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({ error: 'Email va parol majburiy' });
    }

    const user = await usersRepo.findUserByEmail(email);
    if (!user) {
      return res.status(401).json({ error: 'Email yoki parol noto‘g‘ri' });
    }

    const isPasswordValid = await bcrypt.compare(password, user.passwordHash);
    if (!isPasswordValid) {
      return res.status(401).json({ error: 'Email yoki parol noto‘g‘ri' });
    }

    const token = jwt.sign(
      { sub: user.id, email: user.email },
      JWT_SECRET,
      { algorithm: 'HS256', expiresIn: '1h' }
    );

    return res.status(200).json({ token });
  } catch (err) {
    return next(err);
  }
});

module.exports = router;

```

**`src/app.js`** — `/api/auth` route'ini ulaymiz (avvalgi `/api/tasks` va `src/server.js` tuzilmasi saqlanib qoladi):

```javascript
const express = require('express');
const authRoutes = require('./routes/auth.routes');
const tasksRepo = require('./data/tasks.repo');
const authMiddleware = require('./middleware/auth.middleware');
const { validateTaskInput } = require('./utils/validator');

const app = express();
app.use(express.json());

app.use('/api/auth', authRoutes);

app.get('/api/tasks', async (req, res, next) => {
  try {
    const tasks = await tasksRepo.getAllTasks();
    res.status(200).json(tasks);
  } catch (err) {
    next(err);
  }
});

app.get('/api/tasks/:id', async (req, res, next) => {
  try {
    const task = await tasksRepo.getTaskById(req.params.id);
    if (!task) {
      return res.status(404).json({ error: 'Vazifa topilmadi' });
    }
    res.status(200).json(task);
  } catch (err) {
    next(err);
  }
});

app.post('/api/tasks', authMiddleware, async (req, res, next) => {
  try {
    const { title, priority } = req.body;
    const validation = validateTaskInput(title, priority);

    if (!validation.valid) {
      return res.status(400).json({ error: validation.message });
    }

    const created = await tasksRepo.createTask({
      title,
      priority,
      ownerId: req.user.id
    });

    res.status(201).json(created);
  } catch (err) {
    next(err);
  }
});

app.delete('/api/tasks/:id', authMiddleware, async (req, res, next) => {
  try {
    const task = await tasksRepo.getTaskById(req.params.id);
    if (!task) {
      return res.status(404).json({ error: 'Vazifa topilmadi' });
    }

    if (task.ownerId !== req.user.id) {
      return res.status(403).json({ error: 'Boshqa foydalanuvchi yozuvini o‘chirish taqiqlangan' });
    }

    await tasksRepo.deleteTask(req.params.id);
    res.status(204).send();
  } catch (err) {
    next(err);
  }
});

app.use((err, req, res, next) => {
  res.status(500).json({ error: 'Serverda ichki xatolik yuz berdi' });
});

module.exports = app;

```

---

### 5. Autentifikatsiya va himoyalangan route testlari (`tests/auth.routes.test.js`)

Bu test faylida `bcryptjs` parol xeshlash/tekshirish, `POST /api/auth/register` va `POST /api/auth/login` orqali real JWT olish, noto‘g‘ri/soxta token bilan `401` olish hamda boshqa foydalanuvchi tokeni bilan `DELETE /api/tasks/:id` da `403` olish tekshiriladi.

```javascript
const request = require('supertest');
const jwt = require('jsonwebtoken');
const app = require('../src/app');
const tasksRepo = require('../src/data/tasks.repo');

jest.mock('../src/data/tasks.repo');

const JWT_SECRET = process.env.JWT_SECRET || 'dev-jwt-secret-key';

describe('JWT va bcryptjs autentifikatsiya testlari', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  test('POST /api/auth/register — yangi foydalanuvchini 201 bilan yaratadi', async () => {
    const res = await request(app)
      .post('/api/auth/register')
      .send({ email: 'newuser@example.com', password: 'password123' });

    expect(res.status).toBe(201);
    expect(res.body).toMatchObject({ email: 'newuser@example.com' });
    expect(res.body.id).toBeDefined();
    expect(res.body.passwordHash).toBeUndefined();
  });

  test('POST /api/auth/login — to‘g‘ri ma’lumot bilan JWT token qaytaradi', async () => {
    const res = await request(app)
      .post('/api/auth/login')
      .send({ email: 'ali@example.com', password: 'secret123' });

    expect(res.status).toBe(200);
    expect(typeof res.body.token).toBe('string');

    const decoded = jwt.verify(res.body.token, JWT_SECRET);
    expect(decoded.sub).toBe('user-1');
  });

  test('POST /api/auth/login — noto‘g‘ri parol bilan 401 qaytaradi', async () => {
    const res = await request(app)
      .post('/api/auth/login')
      .send({ email: 'ali@example.com', password: 'wrongpassword' });

    expect(res.status).toBe(401);
  });

  test('Yaroqli JWT bilan POST /api/tasks 201 qaytaradi', async () => {
    const loginRes = await request(app)
      .post('/api/auth/login')
      .send({ email: 'ali@example.com', password: 'secret123' });

    const token = loginRes.body.token;
    const mockCreated = {
      id: '101',
      title: 'JWT bilan vazifa',
      priority: 'high',
      ownerId: 'user-1'
    };
    tasksRepo.createTask.mockResolvedValue(mockCreated);

    const res = await request(app)
      .post('/api/tasks')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'JWT bilan vazifa', priority: 'high' });

    expect(res.status).toBe(201);
    expect(res.body).toEqual(mockCreated);
  });

  test('Boshqa foydalanuvchi JWT tokeni bilan begona vazifani o‘chirish 403 qaytaradi', async () => {
    const otherUserToken = jwt.sign(
      { sub: 'user-999', email: 'other@example.com' },
      JWT_SECRET,
      { algorithm: 'HS256', expiresIn: '1h' }
    );

    tasksRepo.getTaskById.mockResolvedValue({
      id: '1',
      title: 'user-1 vazifasi',
      ownerId: 'user-1'
    });

    const res = await request(app)
      .delete('/api/tasks/1')
      .set('Authorization', `Bearer ${otherUserToken}`);

    expect(res.status).toBe(403);
    expect(tasksRepo.deleteTask).not.toHaveBeenCalled();
  });
});

```

---

### 6. CI (`package.json` va `.github/workflows/test.yml`)

GitHub Actions ichida `JWT_SECRET` ni muhit o‘zgaruvchisi (`env`) sifatida berish xavfsizlik jihatidan yaxshi amaliyot hisoblanadi:

```yaml
      - name: Testlar va coverage chegarasini tekshirish
        env:
          JWT_SECRET: ci-test-secret-key
        run: npm run test:coverage

```

`npm run test:coverage` buyrug‘ini ishga tushirganingizda yangi `src/routes/auth.routes.js`, `src/data/users.repo.js` va yangilangan `src/middleware/auth.middleware.js` fayllari ham **80%** coverage talabiga muvofiq tekshiriladi.

1. Paketlarni o‘rnating: `npm install`
2. Testlarni qamrov (coverage) bilan tekshiring: `npm run test:coverage`
* Agar `src/` ichidagi qatorlar qamrovi **80%** dan pastga tushsa, Jest avtomatik ravishda xato qaytaradi va GitHub Actions pipeline'ni to‘xtatadi.
