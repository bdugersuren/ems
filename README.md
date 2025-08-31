Онлайн сургалтын систем: Алхам алхамаар хөтөлбөр
Таны хүсэлтийн дагуу онлайн сургалтын системийг бүтээх алхамуудыг тайлбарлаж байна.

1. Төслийн бүтцийг бүрдүүлэх
Эхлээд төслийн үндсэн хавтас бүтээцээ үүсгэцгээе:

bash
mkdir -p sms/{backend,frontend,db,nginx,volumes/{mysql,static}}
cd sms
2. Backend (ExpressJS + Sequelize) тохируулга
2.1 Backend package.json үүсгэх
bash
cd backend
npm init -y
Дараа нь шаардлагатай пакетуудыг суулгана:

bash
npm install express mysql2 sequelize sequelize-cli cors dotenv bcryptjs jsonwebtoken
npm install --save-dev nodemon
2.2 Backend-ийн үндсэн бүтэц
backend/src хавтас үүсгэж, дараах бүтэцтэй байна:

text
backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── models/
│   │   ├── index.js
│   │   ├── User.js
│   │   ├── Course.js
│   │   └── Lesson.js
│   ├── migrations/
│   ├── seeders/
│   ├── controllers/
│   ├── routes/
│   ├── middlewares/
│   └── app.js
├── .sequelizerc
├── Dockerfile
└── package.json
2.3 Sequelize config файл
.sequelizerc файл үүсгэх:

javascript
const path = require('path');

module.exports = {
  'config': path.resolve('src/config', 'database.js'),
  'models-path': path.resolve('src/models'),
  'seeders-path': path.resolve('src/seeders'),
  'migrations-path': path.resolve('src/migrations')
};
2.4 Database config
src/config/database.js:

javascript
require('dotenv').config();

module.exports = {
  development: {
    username: process.env.DB_USER || 'root',
    password: process.env.DB_PASSWORD || 'password',
    database: process.env.DB_NAME || 'sms_development',
    host: process.env.DB_HOST || 'db',
    dialect: 'mysql'
  },
  test: {
    username: process.env.DB_USER || 'root',
    password: process.env.DB_PASSWORD || 'password',
    database: process.env.DB_NAME_TEST || 'sms_test',
    host: process.env.DB_HOST || 'db',
    dialect: 'mysql'
  },
  production: {
    username: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    host: process.env.DB_HOST,
    dialect: 'mysql'
  }
};
2.5 Жишээ Model (User)
src/models/User.js:

javascript
const { DataTypes } = require('sequelize');
const sequelize = require('../config/database');
const bcrypt = require('bcryptjs');

const User = sequelize.define('User', {
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true
  },
  name: {
    type: DataTypes.STRING,
    allowNull: false
  },
  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true
  },
  password: {
    type: DataTypes.STRING,
    allowNull: false
  },
  role: {
    type: DataTypes.ENUM('student', 'teacher', 'admin'),
    defaultValue: 'student'
  }
}, {
  hooks: {
    beforeCreate: async (user) => {
      user.password = await bcrypt.hash(user.password, 10);
    },
    beforeUpdate: async (user) => {
      if (user.changed('password')) {
        user.password = await bcrypt.hash(user.password, 10);
      }
    }
  }
});

User.prototype.validPassword = async function(password) {
  return await bcrypt.compare(password, this.password);
};

module.exports = User;
2.6 Models index.js
src/models/index.js:

javascript
const sequelize = require('../config/database');
const User = require('./User');
const Course = require('./Course');
const Lesson = require('./Lesson');

// Associations
Course.belongsTo(User, { as: 'instructor', foreignKey: 'instructorId' });
User.hasMany(Course, { as: 'courses', foreignKey: 'instructorId' });

Lesson.belongsTo(Course, { foreignKey: 'courseId' });
Course.hasMany(Lesson, { foreignKey: 'courseId' });

module.exports = {
  sequelize,
  User,
  Course,
  Lesson
};
2.7 Express app
src/app.js:

javascript
const express = require('express');
const cors = require('cors');
const routes = require('./routes');

const app = express();

// Middleware
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.use('/api', routes);

// Error handling
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ message: 'Something went wrong!' });
});

module.exports = app;
2.8 Server эхлүүлэх
src/server.js:

javascript
const app = require('./app');
const { sequelize } = require('./models');

const PORT = process.env.PORT || 3000;

// Sync database and start server
sequelize.sync({ force: false })
  .then(() => {
    console.log('Database synced');
    app.listen(PORT, () => {
      console.log(`Server is running on port ${PORT}`);
    });
  })
  .catch(err => {
    console.error('Unable to sync database:', err);
  });
2.9 Backend Dockerfile
backend/Dockerfile:

dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm install -g sequelize-cli

EXPOSE 3000

CMD ["npm", "run", "dev"]
2.10 Backend package.json scripts
backend/package.json дээр дараах script-үүдийг нэмнэ:

json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "db:migrate": "sequelize-cli db:migrate",
    "db:seed:all": "sequelize-cli db:seed:all",
    "db:reset": "sequelize-cli db:migrate:undo:all && sequelize-cli db:migrate && sequelize-cli db:seed:all"
  }
}
3. Frontend (Astro + React + Tailwind) тохируулга
3.1 Astro проект үүсгэх
bash
cd frontend
npm create astro@latest . -- --template framework-react
3.2 Дараагийн шатнуудыг дагах
bash
npm install
3.3 Tailwind CSS тохируулга
bash
npm install -D tailwindcss
npx tailwindcss init
3.4 Tailwind config
frontend/tailwind.config.mjs:

javascript
/** @type {import('tailwindcss').Config} */
export default {
	content: ['./src/**/*.{astro,html,js,jsx,md,mdx,svelte,ts,tsx,vue}'],
	theme: {
		extend: {},
	},
	plugins: [],
}
3.5 Global CSS
frontend/src/styles/global.css:

css
@tailwind base;
@tailwind components;
@tailwind utilities;
3.6 Astro config
frontend/astro.config.mjs-д дараахыг нэмнэ:

javascript
import { defineConfig } from 'astro/config';
import react from '@astrojs/react';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  integrations: [react(), tailwind()],
  output: 'server' // SSR for dynamic content
});
3.7 Markdown тохируулга
MathJax-ийг ашиглахын тулд:

bash
npm install react mathjax-react
3.8 Markdown компонент үүсгэх
frontend/src/components/MarkdownContent.jsx:

jsx
import { useEffect } from 'react';

const MarkdownContent = ({ content }) => {
  useEffect(() => {
    // MathJax configuration
    if (window.MathJax) {
      window.MathJax.typesetPromise();
    }
  }, [content]);

  return (
    <div 
      className="prose prose-lg max-w-none"
      dangerouslySetInnerHTML={{ __html: content }}
    />
  );
};

export default MarkdownContent;
3.9 Frontend Dockerfile
frontend/Dockerfile:

dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 4321

CMD ["npm", "start"]
4. Docker Compose тохируулга
4.1 Docker Compose (Dev)
docker-compose.dev.yml:

yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    container_name: sms_mysql
    restart: unless-stopped
    env_file:
      - ./db/.env
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - ./volumes/mysql:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - sms_network

  backend:
    build: ./backend
    container_name: sms_backend
    restart: unless-stopped
    env_file:
      - ./backend/.env
    environment:
      DB_HOST: db
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: ${DB_NAME}
      NODE_ENV: development
    ports:
      - "3000:3000"
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      - db
    networks:
      - sms_network
    command: npm run dev

  frontend:
    build: ./frontend
    container_name: sms_frontend
    restart: unless-stopped
    ports:
      - "4321:4321"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    depends_on:
      - backend
    networks:
      - sms_network
    environment:
      - PUBLIC_API_URL=http://localhost:3000

  nginx:
    image: nginx:alpine
    container_name: sms_nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./volumes/static:/static
      - ./nginx/ssl:/etc/nginx/ssl
    depends_on:
      - backend
      - frontend
    networks:
      - sms_network

networks:
  sms_network:
    driver: bridge

volumes:
  mysql_data:
    driver: local
  static_data:
    driver: local
4.2 Database environment file
db/.env:

env
DB_ROOT_PASSWORD=rootpassword
DB_USER=smsuser
DB_PASSWORD=smspassword
DB_NAME=sms_development
4.3 Init SQL
db/init.sql:

sql
CREATE DATABASE IF NOT EXISTS sms_development;
CREATE DATABASE IF NOT EXISTS sms_test;
5. Shell script үүсгэх
5.1 migrate.sh
scripts/migrate.sh:

bash
#!/bin/bash

echo "Running database migrations..."

cd backend

# Check if node_modules exists, if not install dependencies
if [ ! -d "node_modules" ]; then
  echo "Installing backend dependencies..."
  npm install
fi

# Run migrations
echo "Running migrations..."
npm run db:migrate

if [ $? -eq 0 ]; then
  echo "Migrations completed successfully."
else
  echo "Migrations failed."
  exit 1
fi
5.2 seed.sh
scripts/seed.sh:

bash
#!/bin/bash

echo "Seeding database..."

cd backend

# Check if node_modules exists, if not install dependencies
if [ ! -d "node_modules" ]; then
  echo "Installing backend dependencies..."
  npm install
fi

# Run seeds
echo "Running seeds..."
npm run db:seed:all

if [ $? -eq 0 ]; then
  echo "Seeding completed successfully."
else
  echo "Seeding failed."
  exit 1
fi
5.3 resetdb.sh
scripts/resetdb.sh:

bash
#!/bin/bash

echo "Resetting database..."

cd backend

# Check if node_modules exists, if not install dependencies
if [ ! -d "node_modules" ]; then
  echo "Installing backend dependencies..."
  npm install
fi

# Reset database
echo "Resetting database..."
npm run db:reset

if [ $? -eq 0 ]; then
  echo "Database reset completed successfully."
else
  echo "Database reset failed."
  exit 1
fi
Script-үүдээ executable болгох:

bash
chmod +x scripts/*.sh
6. Ажиллуулах заавар
6.1 Development орчинд ажиллуулах
bash
# Environment variables тохируулах
cp backend/.env.example backend/.env
cp db/.env.example db/.env

# Docker compose ажиллуулах
docker-compose -f docker-compose.dev.yml up -d

# Database migration
./scripts/migrate.sh

# Database seeding
./scripts/seed.sh
6.2 Production бэлтгэх
docker-compose.prod.yml үүсгэх (dev compose-той төстэй боловч optimization-үүд нэмнэ):

yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    container_name: sms_mysql_prod
    restart: unless-stopped
    env_file:
      - ./db/.env.prod
    # ... бусад тохируулгууд

  backend:
    build: 
      context: ./backend
      dockerfile: Dockerfile.prod
    # ... бусад тохируулгууд

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
    # ... бусад тохируулгууд

  nginx:
    # SSL тохируулга нэмэх
    volumes:
      - ./nginx/conf.d/prod.conf:/etc/nginx/conf.d/default.conf
      - ./volumes/static:/static
      - /etc/letsencrypt:/etc/letsencrypt
    # ... бусад тохируулгууд
7. Дараагийн алхмууд
API routes бүрэн дүүрэн бичих (User, Course, Lesson)

Authentication system (JWT) бүтээх

Admin panel хөгжүүлэх

File upload (хичээлийн материалууд)

Testing (Jest ашиглан)

CI/CD pipeline бүтээх

Энэ нь таны онлайн сургалтын системийн үндсэн бүтэц юм. Алхам алхамаар хөгжүүлж, функционалуудыг нэмж болно.

API routes бүрэн дүүрэн бичихээд (User, Course, Lesson) өгөөч
API Routes бүрэн хэрэгжүүлэлт
User, Course, Lesson-ийн API routes-уудыг бүрэн хэрэгжүүлье.

1. Backend бүтэц сайжруулах
1.1 Routes бүтэц
backend/src/routes/index.js:

javascript
const express = require('express');
const userRoutes = require('./userRoutes');
const courseRoutes = require('./courseRoutes');
const lessonRoutes = require('./lessonRoutes');
const authRoutes = require('./authRoutes');

const router = express.Router();

router.use('/auth', authRoutes);
router.use('/users', userRoutes);
router.use('/courses', courseRoutes);
router.use('/lessons', lessonRoutes);

module.exports = router;
1.2 Middleware үүсгэх
backend/src/middlewares/auth.js:

javascript
const jwt = require('jsonwebtoken');
const { User } = require('../models');

const authenticate = async (req, res, next) => {
  try {
    const token = req.header('Authorization')?.replace('Bearer ', '');
    
    if (!token) {
      return res.status(401).json({ message: 'Access denied. No token provided.' });
    }

    const decoded = jwt.verify(token, process.env.JWT_SECRET || 'your-secret-key');
    const user = await User.findByPk(decoded.id);
    
    if (!user) {
      return res.status(401).json({ message: 'Invalid token.' });
    }

    req.user = user;
    next();
  } catch (error) {
    res.status(400).json({ message: 'Invalid token.' });
  }
};

const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ 
        message: 'Access denied. Insufficient permissions.' 
      });
    }
    next();
  };
};

module.exports = { authenticate, authorize };
1.3 Auth routes
backend/src/routes/authRoutes.js:

javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const { User } = require('../models');
const { authenticate } = require('../middlewares/auth');

const router = express.Router();

// Бүртгүүлэх
router.post('/register', async (req, res) => {
  try {
    const { name, email, password, role } = req.body;

    // Шалгах: Хэрэглэгч бүртгэлтэй эсэх
    const existingUser = await User.findOne({ where: { email } });
    if (existingUser) {
      return res.status(400).json({ message: 'User already exists' });
    }

    // Шинэ хэрэглэгч үүсгэх
    const user = await User.create({ name, email, password, role });

    // JWT токен үүсгэх
    const token = jwt.sign(
      { id: user.id, email: user.email, role: user.role },
      process.env.JWT_SECRET || 'your-secret-key',
      { expiresIn: '24h' }
    );

    res.status(201).json({
      message: 'User created successfully',
      token,
      user: {
        id: user.id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    res.status(500).json({ message: 'Error creating user', error: error.message });
  }
});

// Нэвтрэх
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;

    // Хэрэглэгч олох
    const user = await User.findOne({ where: { email } });
    if (!user) {
      return res.status(400).json({ message: 'Invalid credentials' });
    }

    // Нууц үг шалгах
    const isValidPassword = await user.validPassword(password);
    if (!isValidPassword) {
      return res.status(400).json({ message: 'Invalid credentials' });
    }

    // JWT токен үүсгэх
    const token = jwt.sign(
      { id: user.id, email: user.email, role: user.role },
      process.env.JWT_SECRET || 'your-secret-key',
      { expiresIn: '24h' }
    );

    res.json({
      message: 'Login successful',
      token,
      user: {
        id: user.id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    res.status(500).json({ message: 'Error logging in', error: error.message });
  }
});

// Өөрийн мэдээлэл авах
router.get('/me', authenticate, async (req, res) => {
  res.json({
    user: {
      id: req.user.id,
      name: req.user.name,
      email: req.user.email,
      role: req.user.role
    }
  });
});

module.exports = router;
1.4 User routes
backend/src/routes/userRoutes.js:

javascript
const express = require('express');
const { User, Course } = require('../models');
const { authenticate, authorize } = require('../middlewares/auth');

const router = express.Router();

// Бүх хэрэглэгчийг авах (Зөвхөн админ)
router.get('/', authenticate, authorize('admin'), async (req, res) => {
  try {
    const users = await User.findAll({
      attributes: { exclude: ['password'] },
      include: [{
        model: Course,
        as: 'courses',
        attributes: ['id', 'title', 'description']
      }]
    });
    res.json(users);
  } catch (error) {
    res.status(500).json({ message: 'Error fetching users', error: error.message });
  }
});

// Нэг хэрэглэгчийг авах
router.get('/:id', authenticate, async (req, res) => {
  try {
    const user = await User.findByPk(req.params.id, {
      attributes: { exclude: ['password'] },
      include: [{
        model: Course,
        as: 'courses',
        attributes: ['id', 'title', 'description']
      }]
    });

    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    // Зөвхөн админ эсвэл өөрөө л хэрэглэгчийн мэдээллийг харж болно
    if (req.user.role !== 'admin' && req.user.id !== parseInt(req.params.id)) {
      return res.status(403).json({ message: 'Access denied' });
    }

    res.json(user);
  } catch (error) {
    res.status(500).json({ message: 'Error fetching user', error: error.message });
  }
});

// Хэрэглэгч шинэчлэх
router.put('/:id', authenticate, async (req, res) => {
  try {
    const { name, email } = req.body;
    const userId = parseInt(req.params.id);

    // Зөвхөн админ эсвэл өөрөө л мэдээллийг шинэчлэх боломжтой
    if (req.user.role !== 'admin' && req.user.id !== userId) {
      return res.status(403).json({ message: 'Access denied' });
    }

    const user = await User.findByPk(userId);
    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    await user.update({ name, email });
    
    res.json({
      message: 'User updated successfully',
      user: {
        id: user.id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    res.status(500).json({ message: 'Error updating user', error: error.message });
  }
});

// Хэрэглэгч устгах (Зөвхөн админ)
router.delete('/:id', authenticate, authorize('admin'), async (req, res) => {
  try {
    const user = await User.findByPk(req.params.id);
    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    await user.destroy();
    res.json({ message: 'User deleted successfully' });
  } catch (error) {
    res.status(500).json({ message: 'Error deleting user', error: error.message });
  }
});

module.exports = router;
1.5 Course Model
backend/src/models/Course.js:

javascript
const { DataTypes } = require('sequelize');
const sequelize = require('../config/database');

const Course = sequelize.define('Course', {
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true
  },
  title: {
    type: DataTypes.STRING,
    allowNull: false,
    validate: {
      notEmpty: true
    }
  },
  description: {
    type: DataTypes.TEXT,
    allowNull: false
  },
  category: {
    type: DataTypes.STRING,
    allowNull: false
  },
  level: {
    type: DataTypes.ENUM('beginner', 'intermediate', 'advanced'),
    defaultValue: 'beginner'
  },
  price: {
    type: DataTypes.DECIMAL(10, 2),
    defaultValue: 0.00
  },
  duration: {
    type: DataTypes.INTEGER, // Хичээлийн тоогоор
    defaultValue: 0
  },
  isPublished: {
    type: DataTypes.BOOLEAN,
    defaultValue: false
  },
  thumbnail: {
    type: DataTypes.STRING,
    allowNull: true
  },
  instructorId: {
    type: DataTypes.INTEGER,
    allowNull: false,
    references: {
      model: 'Users',
      key: 'id'
    }
  }
}, {
  indexes: [
    {
      fields: ['title']
    },
    {
      fields: ['category']
    },
    {
      fields: ['instructorId']
    }
  ]
});

module.exports = Course;
1.6 Course routes
backend/src/routes/courseRoutes.js:

javascript
const express = require('express');
const { Course, User, Lesson } = require('../models');
const { authenticate, authorize } = require('../middlewares/auth');

const router = express.Router();

// Бүх сургалтуудыг авах
router.get('/', async (req, res) => {
  try {
    const { category, level, page = 1, limit = 10 } = req.query;
    const where = { isPublished: true };
    
    if (category) where.category = category;
    if (level) where.level = level;

    const offset = (page - 1) * limit;

    const courses = await Course.findAndCountAll({
      where,
      include: [
        {
          model: User,
          as: 'instructor',
          attributes: ['id', 'name', 'email']
        },
        {
          model: Lesson,
          attributes: ['id', 'title']
        }
      ],
      limit: parseInt(limit),
      offset: offset,
      order: [['createdAt', 'DESC']]
    });

    res.json({
      courses: courses.rows,
      totalPages: Math.ceil(courses.count / limit),
      currentPage: parseInt(page),
      totalCourses: courses.count
    });
  } catch (error) {
    res.status(500).json({ message: 'Error fetching courses', error: error.message });
  }
});

// Нэг сургалтыг авах
router.get('/:id', async (req, res) => {
  try {
    const course = await Course.findByPk(req.params.id, {
      include: [
        {
          model: User,
          as: 'instructor',
          attributes: ['id', 'name', 'email']
        },
        {
          model: Lesson,
          attributes: ['id', 'title', 'order', 'createdAt']
        }
      ]
    });

    if (!course) {
      return res.status(404).json({ message: 'Course not found' });
    }

    // Зөвхөн нийтэлсэн сургалтыг харах боломжтой, эсвэл багш/админ
    if (!course.isPublished && 
        (!req.user || 
         (req.user.role !== 'admin' && req.user.id !== course.instructorId))) {
      return res.status(403).json({ message: 'Access denied' });
    }

    res.json(course);
  } catch (error) {
    res.status(500).json({ message: 'Error fetching course', error: error.message });
  }
});

// Шинэ сургалт үүсгэх (Зөвхөн багш, админ)
router.post('/', authenticate, authorize('teacher', 'admin'), async (req, res) => {
  try {
    const { title, description, category, level, price, duration, thumbnail } = req.body;

    const course = await Course.create({
      title,
      description,
      category,
      level,
      price,
      duration,
      thumbnail,
      instructorId: req.user.id
    });

    const newCourse = await Course.findByPk(course.id, {
      include: [{
        model: User,
        as: 'instructor',
        attributes: ['id', 'name', 'email']
      }]
    });

    res.status(201).json(newCourse);
  } catch (error) {
    res.status(500).json({ message: 'Error creating course', error: error.message });
  }
});

// Сургалт шинэчлэх (Зөвхөн багш, админ)
router.put('/:id', authenticate, async (req, res) => {
  try {
    const course = await Course.findByPk(req.params.id);
    
    if (!course) {
      return res.status(404).json({ message: 'Course not found' });
    }

    // Зөвхөн сургалтын багш эсвэл админ л шинэчлэх боломжтой
    if (req.user.role !== 'admin' && req.user.id !== course.instructorId) {
      return res.status(403).json({ message: 'Access denied' });
    }

    await course.update(req.body);
    
    const updatedCourse = await Course.findByPk(course.id, {
      include: [{
        model: User,
        as: 'instructor',
        attributes: ['id', 'name', 'email']
      }]
    });

    res.json(updatedCourse);
  } catch (error) {
    res.status(500).json({ message: 'Error updating course', error: error.message });
  }
});

// Сургалт устгах (Зөвхөн багш, админ)
router.delete('/:id', authenticate, async (req, res) => {
  try {
    const course = await Course.findByPk(req.params.id);
    
    if (!course) {
      return res.status(404).json({ message: 'Course not found' });
    }

    // Зөвхөн сургалтын багш эсвэл админ л устгах боломжтой
    if (req.user.role !== 'admin' && req.user.id !== course.instructorId) {
      return res.status(403).json({ message: 'Access denied' });
    }

    await course.destroy();
    res.json({ message: 'Course deleted successfully' });
  } catch (error) {
    res.status(500).json({ message: 'Error deleting course', error: error.message });
  }
});

// Миний сургалтуудыг авах
router.get('/instructor/my-courses', authenticate, authorize('teacher', 'admin'), async (req, res) => {
  try {
    const courses = await Course.findAll({
      where: { instructorId: req.user.id },
      include: [{
        model: Lesson,
        attributes: ['id', 'title', 'order']
      }],
      order: [['createdAt', 'DESC']]
    });

    res.json(courses);
  } catch (error) {
    res.status(500).json({ message: 'Error fetching courses', error: error.message });
  }
});

module.exports = router;
1.7 Lesson Model
backend/src/models/Lesson.js:

javascript
const { DataTypes } = require('sequelize');
const sequelize = require('../config/database');

const Lesson = sequelize.define('Lesson', {
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true
  },
  title: {
    type: DataTypes.STRING,
    allowNull: false,
    validate: {
      notEmpty: true
    }
  },
  content: {
    type: DataTypes.TEXT,
    allowNull: false
  },
  order: {
    type: DataTypes.INTEGER,
    allowNull: false,
    defaultValue: 0
  },
  videoUrl: {
    type: DataTypes.STRING,
    allowNull: true
  },
  duration: {
    type: DataTypes.INTEGER, // Минутаар
    defaultValue: 0
  },
  isPublished: {
    type: DataTypes.BOOLEAN,
    defaultValue: false
  },
  courseId: {
    type: DataTypes.INTEGER,
    allowNull: false,
    references: {
      model: 'Courses',
      key: 'id'
    }
  }
}, {
  indexes: [
    {
      fields: ['courseId']
    },
    {
      fields: ['order']
    }
  ]
});

module.exports = Lesson;
1.8 Lesson routes
backend/src/routes/lessonRoutes.js:

javascript
const express = require('express');
const { Lesson, Course } = require('../models');
const { authenticate, authorize } = require('../middlewares/auth');

const router = express.Router();

// Тодорхой сургалтын бүх хичээлүүдийг авах
router.get('/course/:courseId', async (req, res) => {
  try {
    const course = await Course.findByPk(req.params.courseId);
    
    if (!course) {
      return res.status(404).json({ message: 'Course not found' });
    }

    // Зөвхөн нийтэлсэн сургалтын хичээлүүдийг харах боломжтой, эсвэл багш/админ
    if (!course.isPublished && 
        (!req.user || 
         (req.user.role !== 'admin' && req.user.id !== course.instructorId))) {
      return res.status(403).json({ message: 'Access denied' });
    }

    const lessons = await Lesson.findAll({
      where: { courseId: req.params.courseId },
      order: [['order', 'ASC']]
    });

    res.json(lessons);
  } catch (error) {
    res.status(500).json({ message: 'Error fetching lessons', error: error.message });
  }
});

// Нэг хичээлийг авах
router.get('/:id', async (req, res) => {
  try {
    const lesson = await Lesson.findByPk(req.params.id, {
      include: [{
        model: Course,
        attributes: ['id', 'title', 'instructorId', 'isPublished']
      }]
    });

    if (!lesson) {
      return res.status(404).json({ message: 'Lesson not found' });
    }

    // Зөвхөн нийтэлсэн сургалтын хичээлийг харах боломжтой, эсвэл багш/админ
    if (!lesson.Course.isPublished && 
        (!req.user || 
         (req.user.role !== 'admin' && req.user.id !== lesson.Course.instructorId))) {
      return res.status(403).json({ message: 'Access denied' });
    }

    res.json(lesson);
  } catch (error) {
    res.status(500).json({ message: 'Error fetching lesson', error: error.message });
  }
});

// Шинэ хичээл үүсгэх (Зөвхөн багш, админ)
router.post('/', authenticate, authorize('teacher', 'admin'), async (req, res) => {
  try {
    const { title, content, order, videoUrl, duration, courseId } = req.body;

    // Сургалт байгаа эсэхийг шалгах
    const course = await Course.findByPk(courseId);
    if (!course) {
      return res.status(404).json({ message: 'Course not found' });
    }

    // Зөвхөн сургалтын багш эсвэл админ л хичээл нэмж болно
    if (req.user.role !== 'admin' && req.user.id !== course.instructorId) {
      return res.status(403).json({ message: 'Access denied' });
    }

    const lesson = await Lesson.create({
      title,
      content,
      order,
      videoUrl,
      duration,
      courseId
    });

    res.status(201).json(lesson);
  } catch (error) {
    res.status(500).json({ message: 'Error creating lesson', error: error.message });
  }
});

// Хичээл шинэчлэх (Зөвхөн багш, админ)
router.put('/:id', authenticate, async (req, res) => {
  try {
    const lesson = await Lesson.findByPk(req.params.id, {
      include: [{
        model: Course,
        attributes: ['id', 'instructorId']
      }]
    });
    
    if (!lesson) {
      return res.status(404).json({ message: 'Lesson not found' });
    }

    // Зөвхөн сургалтын багш эсвэл админ л шинэчлэх боломжтой
    if (req.user.role !== 'admin' && req.user.id !== lesson.Course.instructorId) {
      return res.status(403).json({ message: 'Access denied' });
    }

    await lesson.update(req.body);
    res.json(lesson);
  } catch (error) {
    res.status(500).json({ message: 'Error updating lesson', error: error.message });
  }
});

// Хичээл устгах (Зөвхөн багш, админ)
router.delete('/:id', authenticate, async (req, res) => {
  try {
    const lesson = await Lesson.findByPk(req.params.id, {
      include: [{
        model: Course,
        attributes: ['id', 'instructorId']
      }]
    });
    
    if (!lesson) {
      return res.status(404).json({ message: 'Lesson not found' });
    }

    // Зөвхөн сургалтын багш эсвэл админ л устгах боломжтой
    if (req.user.role !== 'admin' && req.user.id !== lesson.Course.instructorId) {
      return res.status(403).json({ message: 'Access denied' });
    }

    await lesson.destroy();
    res.json({ message: 'Lesson deleted successfully' });
  } catch (error) {
    res.status(500).json({ message: 'Error deleting lesson', error: error.message });
  }
});

module.exports = router;
2. Migrations үүсгэх
2.1 Migration script үүсгэх
scripts/migrate.sh-д дараахыг нэмнэ:

bash
#!/bin/bash

echo "Running database migrations..."

cd backend

# Check if node_modules exists, if not install dependencies
if [ ! -d "node_modules" ]; then
  echo "Installing backend dependencies..."
  npm install
fi

# Migrations үүсгэх (хэрэгтэй бол)
echo "Creating migrations if needed..."
npx sequelize-cli migration:generate --name create-users
npx sequelize-cli migration:generate --name create-courses
npx sequelize-cli migration:generate --name create-lessons

# Run migrations
echo "Running migrations..."
npx sequelize-cli db:migrate

if [ $? -eq 0 ]; then
  echo "Migrations completed successfully."
else
  echo "Migrations failed."
  exit 1
fi
2.2 User migration
backend/src/migrations/XXXXXX-create-users.js:

javascript
'use strict';

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('Users', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      name: {
        type: Sequelize.STRING,
        allowNull: false
      },
      email: {
        type: Sequelize.STRING,
        allowNull: false,
        unique: true
      },
      password: {
        type: Sequelize.STRING,
        allowNull: false
      },
      role: {
        type: Sequelize.ENUM('student', 'teacher', 'admin'),
        defaultValue: 'student'
      },
      createdAt: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updatedAt: {
        allowNull: false,
        type: Sequelize.DATE
      }
    });
  },
  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('Users');
  }
};
2.3 Course migration
backend/src/migrations/XXXXXX-create-courses.js:

javascript
'use strict';

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('Courses', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      title: {
        type: Sequelize.STRING,
        allowNull: false
      },
      description: {
        type: Sequelize.TEXT,
        allowNull: false
      },
      category: {
        type: Sequelize.STRING,
        allowNull: false
      },
      level: {
        type: Sequelize.ENUM('beginner', 'intermediate', 'advanced'),
        defaultValue: 'beginner'
      },
      price: {
        type: Sequelize.DECIMAL(10, 2),
        defaultValue: 0.00
      },
      duration: {
        type: Sequelize.INTEGER,
        defaultValue: 0
      },
      isPublished: {
        type: Sequelize.BOOLEAN,
        defaultValue: false
      },
      thumbnail: {
        type: Sequelize.STRING,
        allowNull: true
      },
      instructorId: {
        type: Sequelize.INTEGER,
        allowNull: false,
        references: {
          model: 'Users',
          key: 'id'
        },
        onUpdate: 'CASCADE',
        onDelete: 'CASCADE'
      },
      createdAt: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updatedAt: {
        allowNull: false,
        type: Sequelize.DATE
      }
    });

    await queryInterface.addIndex('Courses', ['title']);
    await queryInterface.addIndex('Courses', ['category']);
    await queryInterface.addIndex('Courses', ['instructorId']);
  },
  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('Courses');
  }
};
2.4 Lesson migration
backend/src/migrations/XXXXXX-create-lessons.js:

javascript
'use strict';

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('Lessons', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      title: {
        type: Sequelize.STRING,
        allowNull: false
      },
      content: {
        type: Sequelize.TEXT,
        allowNull: false
      },
      order: {
        type: Sequelize.INTEGER,
        allowNull: false,
        defaultValue: 0
      },
      videoUrl: {
        type: Sequelize.STRING,
        allowNull: true
      },
      duration: {
        type: Sequelize.INTEGER,
        defaultValue: 0
      },
      isPublished: {
        type: Sequelize.BOOLEAN,
        defaultValue: false
      },
      courseId: {
        type: Sequelize.INTEGER,
        allowNull: false,
        references: {
          model: 'Courses',
          key: 'id'
        },
        onUpdate: 'CASCADE',
        onDelete: 'CASCADE'
      },
      createdAt: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updatedAt: {
        allowNull: false,
        type: Sequelize.DATE
      }
    });

    await queryInterface.addIndex('Lessons', ['courseId']);
    await queryInterface.addIndex('Lessons', ['order']);
  },
  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('Lessons');
  }
};
3. Seeders үүсгэх
3.1 Seeder script
scripts/seed.sh:

bash
#!/bin/bash

echo "Seeding database..."

cd backend

# Check if node_modules exists, if not install dependencies
if [ ! -d "node_modules" ]; then
  echo "Installing backend dependencies..."
  npm install
fi

# Seeders үүсгэх (хэрэгтэй бол)
echo "Creating seeders if needed..."
npx sequelize-cli seed:generate --name demo-users
npx sequelize-cli seed:generate --name demo-courses
npx sequelize-cli seed:generate --name demo-lessons

# Run seeds
echo "Running seeds..."
npx sequelize-cli db:seed:all

if [ $? -eq 0 ]; then
  echo "Seeding completed successfully."
else
  echo "Seeding failed."
  exit 1
fi
3.2 User seeder
backend/src/seeders/XXXXXX-demo-users.js:

javascript
'use strict';
const bcrypt = require('bcryptjs');

module.exports = {
  up: async (queryInterface, Sequelize) => {
    const hashedPassword = await bcrypt.hash('password123', 10);
    
    await queryInterface.bulkInsert('Users', [
      {
        name: 'Admin User',
        email: 'admin@example.com',
        password: hashedPassword,
        role: 'admin',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Teacher One',
        email: 'teacher1@example.com',
        password: hashedPassword,
        role: 'teacher',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Teacher Two',
        email: 'teacher2@example.com',
        password: hashedPassword,
        role: 'teacher',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Student One',
        email: 'student1@example.com',
        password: hashedPassword,
        role: 'student',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Student Two',
        email: 'student2@example.com',
        password: hashedPassword,
        role: 'student',
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ], {});
  },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.bulkDelete('Users', null, {});
  }
};
3.3 Course seeder
backend/src/seeders/XXXXXX-demo-courses.js:

javascript
'use strict';

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.bulkInsert('Courses', [
      {
        title: 'JavaScript Basics',
        description: 'Learn the fundamentals of JavaScript programming',
        category: 'Programming',
        level: 'beginner',
        price: 0.00,
        duration: 10,
        isPublished: true,
        thumbnail: null,
        instructorId: 2, // Teacher One
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        title: 'Advanced React Development',
        description: 'Master React with advanced patterns and best practices',
        category: 'Web Development',
        level: 'advanced',
        price: 49.99,
        duration: 15,
        isPublished: true,
        thumbnail: null,
        instructorId: 3, // Teacher Two
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        title: 'Node.js Backend Development',
        description: 'Build scalable backend services with Node.js',
        category: 'Backend Development',
        level: 'intermediate',
        price: 29.99,
        duration: 12,
        isPublished: false,
        thumbnail: null,
        instructorId: 2, // Teacher One
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ], {});
  },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.bulkDelete('Courses', null, {});
  }
};
3.4 Lesson seeder
backend/src/seeders/XXXXXX-demo-lessons.js:

javascript
'use strict';

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.bulkInsert('Lessons', [
      {
        title: 'Introduction to JavaScript',
        content: 'JavaScript is a programming language...',
        order: 1,
        videoUrl: null,
        duration: 30,
        isPublished: true,
        courseId: 1,
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        title: 'Variables and Data Types',
        content: 'In JavaScript, you can declare variables using var, let, or const...',
        order: 2,
        videoUrl: null,
        duration: 45,
        isPublished: true,
        courseId: 1,
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        title: 'React Components Deep Dive',
        content: 'React components are the building blocks of React applications...',
        order: 1,
        videoUrl: null,
        duration: 60,
        isPublished: true,
        courseId: 2,
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ], {});
  },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.bulkDelete('Lessons', null, {});
  }
};
4. Environment variables тохируулах
backend/.env:

env
NODE_ENV=development
PORT=3000
DB_HOST=db
DB_USER=smsuser
DB_PASSWORD=smspassword
DB_NAME=sms_development
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
5. API ажиллуулах
Одоо таны бүрэн API бэлэн боллоо. Дараах endpoint-уудыг ашиглах боломжтой:

Auth Endpoints
POST /api/auth/register - Бүртгүүлэх

POST /api/auth/login - Нэвтрэх

GET /api/auth/me - Өөрийн мэдээлэл

User Endpoints
GET /api/users - Бүх хэрэглэгчид (admin only)

GET /api/users/:id - Нэг хэрэглэгч

PUT /api/users/:id - Хэрэглэгч шинэчлэх

Authentication system (JWT) бүтээх хэсгийг алхам алхамара заагаад өгөөч
Authentication System (JWT) бүтээх алхам алхамаар
Алхам 1: Шаардлагатай пакетуудыг суулгах
Backend хавтсанд дараах пакетуудыг суулгана:

bash
cd backend
npm install bcryptjs jsonwebtoken
Алхам 2: Environment variable тохируулах
backend/.env файлд дараах мөрүүдийг нэмнэ:

env
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=24h
Алхам 3: User Model дээр нууц үг боловсруулах функц нэмэх
backend/src/models/User.js файлыг шинэчлэнэ:

javascript
const { DataTypes } = require('sequelize');
const sequelize = require('../config/database');
const bcrypt = require('bcryptjs');

const User = sequelize.define('User', {
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true
  },
  name: {
    type: DataTypes.STRING,
    allowNull: false
  },
  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true,
    validate: {
      isEmail: true
    }
  },
  password: {
    type: DataTypes.STRING,
    allowNull: false,
    validate: {
      len: [6, 100] // Хамгийн багадаа 6 тэмдэгт
    }
  },
  role: {
    type: DataTypes.ENUM('student', 'teacher', 'admin'),
    defaultValue: 'student'
  }
}, {
  hooks: {
    beforeCreate: async (user) => {
      user.password = await bcrypt.hash(user.password, 12);
    },
    beforeUpdate: async (user) => {
      if (user.changed('password')) {
        user.password = await bcrypt.hash(user.password, 12);
      }
    }
  }
});

// Нууц үг шалгах метод
User.prototype.validPassword = async function(password) {
  return await bcrypt.compare(password, this.password);
};

// JWT токен үүсгэх метод
User.prototype.generateAuthToken = function() {
  const jwt = require('jsonwebtoken');
  return jwt.sign(
    { 
      id: this.id, 
      email: this.email, 
      role: this.role 
    },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRES_IN }
  );
};

// JSON буцаахдаа нууц үгийг устгах
User.prototype.toJSON = function() {
  const values = Object.assign({}, this.get());
  delete values.password;
  return values;
};

module.exports = User;
Алхам 4: Auth middleware үүсгэх
backend/src/middlewares/auth.js файл үүсгэх:

javascript
const jwt = require('jsonwebtoken');
const { User } = require('../models');

const authenticate = async (req, res, next) => {
  try {
    // Header-с токенийг авах
    const authHeader = req.header('Authorization');
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ 
        success: false,
        message: 'Access denied. No token provided.' 
      });
    }

    const token = authHeader.substring(7); // "Bearer " гэдгийг устгах

    // Токенийг баталгаажуулах
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Хэрэглэгчийг олох
    const user = await User.findByPk(decoded.id, {
      attributes: { exclude: ['password'] }
    });
    
    if (!user) {
      return res.status(401).json({ 
        success: false,
        message: 'Invalid token. User not found.' 
      });
    }

    // Request-д хэрэглэгчийн мэдээллийг оноох
    req.user = user;
    next();
  } catch (error) {
    if (error.name === 'JsonWebTokenError') {
      return res.status(401).json({ 
        success: false,
        message: 'Invalid token.' 
      });
    }
    
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({ 
        success: false,
        message: 'Token expired.' 
      });
    }

    res.status(500).json({ 
      success: false,
      message: 'Server error during authentication.' 
    });
  }
};

const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ 
        success: false,
        message: 'Authentication required.' 
      });
    }

    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ 
        success: false,
        message: 'Access denied. Insufficient permissions.' 
      });
    }
    
    next();
  };
};

module.exports = { authenticate, authorize };
Алхам 5: Auth controller үүсгэх
backend/src/controllers/authController.js файл үүсгэх:

javascript
const { User } = require('../models');

const authController = {
  // Бүртгүүлэх
  register: async (req, res) => {
    try {
      const { name, email, password, role = 'student' } = req.body;

      // Шалгах: Бүх талбарууд байгаа эсэх
      if (!name || !email || !password) {
        return res.status(400).json({
          success: false,
          message: 'Name, email, and password are required.'
        });
      }

      // Шалгах: Хэрэглэгч бүртгэлтэй эсэх
      const existingUser = await User.findOne({ where: { email } });
      if (existingUser) {
        return res.status(400).json({
          success: false,
          message: 'User already exists with this email.'
        });
      }

      // Шинэ хэрэглэгч үүсгэх
      const user = await User.create({ name, email, password, role });

      // JWT токен үүсгэх
      const token = user.generateAuthToken();

      res.status(201).json({
        success: true,
        message: 'User created successfully',
        token,
        user: user.toJSON()
      });
    } catch (error) {
      console.error('Registration error:', error);
      
      if (error.name === 'SequelizeValidationError') {
        const errors = error.errors.map(err => ({
          field: err.path,
          message: err.message
        }));
        
        return res.status(400).json({
          success: false,
          message: 'Validation error',
          errors
        });
      }

      res.status(500).json({
        success: false,
        message: 'Error creating user',
        error: error.message
      });
    }
  },

  // Нэвтрэх
  login: async (req, res) => {
    try {
      const { email, password } = req.body;

      // Шалгах: Бүх талбарууд байгаа эсэх
      if (!email || !password) {
        return res.status(400).json({
          success: false,
          message: 'Email and password are required.'
        });
      }

      // Хэрэглэгч олох
      const user = await User.findOne({ where: { email } });
      if (!user) {
        return res.status(400).json({
          success: false,
          message: 'Invalid email or password.'
        });
      }

      // Нууц үг шалгах
      const isValidPassword = await user.validPassword(password);
      if (!isValidPassword) {
        return res.status(400).json({
          success: false,
          message: 'Invalid email or password.'
        });
      }

      // JWT токен үүсгэх
      const token = user.generateAuthToken();

      res.json({
        success: true,
        message: 'Login successful',
        token,
        user: user.toJSON()
      });
    } catch (error) {
      console.error('Login error:', error);
      res.status(500).json({
        success: false,
        message: 'Error logging in',
        error: error.message
      });
    }
  },

  // Өөрийн мэдээлэл авах
  getMe: async (req, res) => {
    try {
      res.json({
        success: true,
        user: req.user
      });
    } catch (error) {
      console.error('Get me error:', error);
      res.status(500).json({
        success: false,
        message: 'Error fetching user data',
        error: error.message
      });
    }
  },

  // Токен шинэчлэх
  refreshToken: async (req, res) => {
    try {
      const user = await User.findByPk(req.user.id);
      const token = user.generateAuthToken();

      res.json({
        success: true,
        message: 'Token refreshed successfully',
        token,
        user: user.toJSON()
      });
    } catch (error) {
      console.error('Refresh token error:', error);
      res.status(500).json({
        success: false,
        message: 'Error refreshing token',
        error: error.message
      });
    }
  }
};

module.exports = authController;
Алхам 6: Auth routes үүсгэх
backend/src/routes/authRoutes.js файл үүсгэх:

javascript
const express = require('express');
const authController = require('../controllers/authController');
const { authenticate } = require('../middlewares/auth');

const router = express.Router();

// Бүртгүүлэх
router.post('/register', authController.register);

// Нэвтрэх
router.post('/login', authController.login);

// Өөрийн мэдээлэл авах
router.get('/me', authenticate, authController.getMe);

// Токен шинэчлэх
router.post('/refresh', authenticate, authController.refreshToken);

module.exports = router;
Алхам 7: Үндсэн routes файлыг шинэчлэх
backend/src/routes/index.js файлыг шинэчлэнэ:

javascript
const express = require('express');
const userRoutes = require('./userRoutes');
const courseRoutes = require('./courseRoutes');
const lessonRoutes = require('./lessonRoutes');
const authRoutes = require('./authRoutes');

const router = express.Router();

// Auth routes
router.use('/auth', authRoutes);

// API routes (Authentication шаардлагатай)
router.use('/users', userRoutes);
router.use('/courses', courseRoutes);
router.use('/lessons', lessonRoutes);

// Health check endpoint
router.get('/health', (req, res) => {
  res.json({ 
    success: true, 
    message: 'Server is running', 
    timestamp: new Date().toISOString() 
  });
});

module.exports = router;
Алхам 8: Бусад routes-уудыг Authentication-той холбох
Жишээ нь: backend/src/routes/userRoutes.js файлыг шинэчлэнэ:

javascript
const express = require('express');
const { User, Course } = require('../models');
const { authenticate, authorize } = require('../middlewares/auth'); // Энд нэмнэ

const router = express.Router();

// Бүх routes-ууд authentication шаардлагатай болгох
router.use(authenticate);

// Бүх хэрэглэгчийг авах (Зөвхөн админ)
router.get('/', authorize('admin'), async (req, res) => {
  // ... өмнөх код
});

// Бусад routes-ууд
// ...
courseRoutes.js болон lessonRoutes.js файлуудад мөн адил authenticate middleware нэмнэ.

Алхам 9: Auth-related seeders үүсгэх
backend/src/seeders/XXXXXX-demo-users.js файлыг шинэчлэнэ:

javascript
'use strict';
const bcrypt = require('bcryptjs');

module.exports = {
  up: async (queryInterface, Sequelize) => {
    const hashedPassword = await bcrypt.hash('password123', 12);
    
    return queryInterface.bulkInsert('Users', [
      {
        name: 'Admin User',
        email: 'admin@sms.com',
        password: hashedPassword,
        role: 'admin',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Багш Жон',
        email: 'teacher.john@sms.com',
        password: hashedPassword,
        role: 'teacher',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Багш Сара',
        email: 'teacher.sara@sms.com',
        password: hashedPassword,
        role: 'teacher',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Оюутан Бат',
        email: 'student.bat@sms.com',
        password: hashedPassword,
        role: 'student',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Оюутан Сүрэн',
        email: 'student.suren@sms.com',
        password: hashedPassword,
        role: 'student',
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ], {});
  },

  down: async (queryInterface, Sequelize) => {
    return queryInterface.bulkDelete('Users', null, {});
  }
};
Алхам 10: API-г тестэх
10.1 Authentication тестэх curl командууд:
Бүртгүүлэх:

bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Шинэ оюутан",
    "email": "newstudent@sms.com",
    "password": "password123",
    "role": "student"
  }'
Нэвтрэх:

bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "student.bat@sms.com",
    "password": "password123"
  }'
Өөрийн мэдээлэл авах:

bash
curl -X GET http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>"
Хэрэглэгчийн жагсаалт авах (админ эрхтэй):

bash
curl -X GET http://localhost:3000/api/users \
  -H "Authorization: Bearer <ADMIN_JWT_TOKEN>"
Алхам 11: Frontend-д Token хадгалах
Frontend-д token-ийг хадгалахын тулд (жишээ нь React компонент):

javascript
// Auth контекст үүсгэх
import React, { createContext, useContext, useState, useEffect } from 'react';

const AuthContext = createContext();

export const useAuth = () => {
  return useContext(AuthContext);
};

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (token) {
      // Token байгаа бол хэрэглэгчийн мэдээлэл авах
      fetchUserData();
    } else {
      setLoading(false);
    }
  }, [token]);

  const fetchUserData = async () => {
    try {
      const response = await fetch('http://localhost:3000/api/auth/me', {
        headers: {
          'Authorization': `Bearer ${token}`
        }
      });
      
      if (response.ok) {
        const data = await response.json();
        setUser(data.user);
      } else {
        // Token хүчингүй бол token-ийг устгах
        logout();
      }
    } catch (error) {
      console.error('Error fetching user data:', error);
      logout();
    } finally {
      setLoading(false);
    }
  };

  const login = async (email, password) => {
    try {
      const response = await fetch('http://localhost:3000/api/auth/login', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ email, password })
      });

      const data = await response.json();
      
      if (data.success) {
        localStorage.setItem('token', data.token);
        setToken(data.token);
        setUser(data.user);
        return { success: true };
      } else {
        return { success: false, message: data.message };
      }
    } catch (error) {
      return { success: false, message: 'Network error' };
    }
  };

  const register = async (userData) => {
    try {
      const response = await fetch('http://localhost:3000/api/auth/register', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(userData)
      });

      const data = await response.json();
      
      if (data.success) {
        localStorage.setItem('token', data.token);
        setToken(data.token);
        setUser(data.user);
        return { success: true };
      } else {
        return { success: false, message: data.message, errors: data.errors };
      }
    } catch (error) {
      return { success: false, message: 'Network error' };
    }
  };

  const logout = () => {
    localStorage.removeItem('token');
    setToken(null);
    setUser(null);
  };

  const value = {
    user,
    token,
    login,
    register,
    logout,
    loading
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
};
Алхам 12: API дуудлага хийхдээ Token оруулах
Frontend-ээс API дуудлага хийхдээ:

javascript
const fetchWithAuth = async (url, options = {}) => {
  const token = localStorage.getItem('token');
  
  const headers = {
    'Content-Type': 'application/json',
    ...options.headers
  };
  
  if (token) {
    headers['Authorization'] = `Bearer ${token}`;
  }
  
  const response = await fetch(url, {
    ...options,
    headers
  });
  
  if (response.status === 401) {
    // Token хүчингүй бол нэвтрэх хуудасруу чиглүүлэх
    localStorage.removeItem('token');
    window.location.href = '/login';
    return;
  }
  
  return response;
};

// Жишээ: Хичээлүүдийг авах
const fetchLessons = async (courseId) => {
  try {
    const response = await fetchWithAuth(
      `http://localhost:3000/api/lessons/course/${courseId}`
    );
    
    if (response.ok) {
      return await response.json();
    } else {
      throw new Error('Failed to fetch lessons');
    }
  } catch (error) {
    console.error('Error fetching lessons:', error);
    throw error;
  }
};
Энэ бүх алхмуудыг дагаснаар таны онлайн сургалтын системд бүрэн ажилладаг JWT суурилсан authentication систем бэлэн болно.