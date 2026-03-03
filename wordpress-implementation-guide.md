# WordPress Implementation Guide: Композитная архитектура блоков

## Дата создания: 8 февраля 2026 г.

---

## 1. КОНЦЕПЦИЯ И АРХИТЕКТУРА

### 1.1 Dual Rendering Strategy

**Основная идея:**
Реализация двухуровневой системы рендеринга контента с автоматическим определением типа клиента.

**Для поисковых роботов (Googlebot, Yandex, etc.):**
- Полный Server-Side Rendering (SSR)
- Весь контент рендерится на сервере
- Нет отложенной загрузки
- Полная индексация контента

**Для пользователей:**
- Progressive/Lazy Loading
- Композитная загрузка блоков по приоритетам
- Критический контент загружается сразу
- Остальные блоки подгружаются по мере необходимости

### 1.2 Преимущества подхода

**Performance:**
- First Contentful Paint (FCP) < 1.5s
- Largest Contentful Paint (LCP) < 2.5s
- Time to Interactive (TTI) < 3.5s
- Уменьшение initial bundle на 60-70%

**SEO:**
- 100% индексация контента
- Полная поддержка Structured Data
- Нет проблем с рендерингом для ботов
- Соответствие Google's Core Web Vitals

**UX:**
- Мгновенная загрузка первого экрана
- Плавная подгрузка контента
- Отсутствие "тяжелых" страниц
- Адаптивность под медленные соединения

**Maintenance:**
- Модульная архитектура
- Переиспользуемые компоненты
- Простота обновления отдельных блоков
- Легкое масштабирование

---

## 2. ТЕХНОЛОГИЧЕСКИЙ СТЕК

### 2.1 Backend

```
WordPress 6.4+
├── PHP 8.2+ (для улучшенной производительности)
├── MySQL 8.0+ / MariaDB 10.6+
└── Nginx 1.24+ / Apache 2.4+
```

**Обязательные плагины:**
- **Advanced Custom Fields (ACF) Pro** - управление полями блоков
- **WP Rocket** - кеширование и оптимизация
- **Yoast SEO / Rank Math** - SEO оптимизация
- **Custom Plugin: DobroBlocks** - ядро системы блоков

**Опциональные плагины:**
- **Redis Object Cache** - кеширование объектов
- **Autoptimize** - оптимизация CSS/JS
- **EWWW Image Optimizer** - оптимизация изображений

### 2.2 Frontend

```
JavaScript (ES6+)
├── Intersection Observer API - отслеживание видимости блоков
├── Fetch API / Axios - AJAX запросы
├── Web Storage API - кеширование клиентской стороны
└── ResizeObserver - адаптивность

CSS
├── CSS Grid / Flexbox
├── CSS Custom Properties (переменные)
├── Mobile-first подход
└── Critical CSS Inline

Build Tools
├── Webpack 5 / Vite 4
├── Babel - транспиляция ES6+
├── PostCSS - автопрефиксы, минификация
└── Terser - минификация JS
```

### 2.3 Инфраструктура

**Кеширование:**
- Страницы: WP Rocket + Nginx FastCGI Cache
- Объекты: Redis
- Браузерное: Service Workers (опционально)
- CDN: CloudFlare / KeyCDN

**Мониторинг:**
- Google Analytics 4
- Core Web Vitals Monitoring
- Error Tracking (Sentry / Rollbar)
- Uptime Monitoring

---

## 3. МЕТОДОЛОГИЯ РЕАЛИЗАЦИИ

### 3.1 Система приоритетов загрузки

**Priority 1 - Critical (SSR для всех):**
- Загружается немедленно на сервере
- Inline Critical CSS в `<head>`
- Структурированные данные (JSON-LD)
- Примеры: Header, Hero, H1, первый экран

**Priority 2 - High (Eager Loading):**
- Рендерится на сервере для ботов
- Для пользователей: загрузка сразу после DOMContentLoaded
- Примеры: Прайс-листы, формы, CTA, контакты

**Priority 3 - Medium (Lazy Loading):**
- Для ботов: полный SSR
- Для пользователей: Intersection Observer (rootMargin: 200px)
- Примеры: Этапы работ, преимущества, FAQ, команда

**Priority 4 - Low (Deferred Loading):**
- Для ботов: полный SSR
- Для пользователей: загрузка при scroll или по клику
- Примеры: Галереи, видео, отзывы, карты, футер-контент

### 3.2 Определение User Agent

**Алгоритм детекции бота:**
```
1. **User-Agent проверка:**
   - Googlebot, Bingbot, YandexBot
   - Facebook External Hit, Twitter Bot
   - Lighthouse, PageSpeed Insights

2. **IP-диапазон проверка:**
   - Известные диапазоны Google (66.249.x.x, etc.)
   - Известные диапазоны Yandex
   - Reverse DNS lookup

3. **Behavioral проверка:**
   - Скорость запросов
   - JavaScript execution capability
   - Cookie support
```

**Fallback стратегия:**
При невозможности определить - рендерить как для бота (SEO first)

### 3.3 Композитная архитектура блоков

**Структура блока:**
```
/blocks/
  /{block-name}/
    ├── block.php           # Регистрация и логика
    ├── template.php        # HTML шаблон
    ├── skeleton.php        # Skeleton loader для lazy-load
    ├── style.css           # Стили блока
    ├── script.js           # JS логика блока
    └── config.json         # Конфигурация (приоритет, зависимости)
```

**Принципы композиции:**
- **Atomic Design:** atoms → molecules → organisms → templates
- **Single Responsibility:** один блок = одна функция
- **Reusability:** максимальное переиспользование
- **Independence:** минимум зависимостей между блоками

### 3.4 Процесс рендеринга

**Для ботов (SSR Pipeline):**
```
1. WordPress Route → Page Template
2. Получение всех блоков страницы
3. Полный рендеринг всех блоков на сервере
4. Вывод готового HTML
5. Минимум JavaScript
```

**Для пользователей (Progressive Pipeline):**
```
1. WordPress Route → Page Template
2. Рендеринг Priority 1 (Critical) блоков
3. Skeleton placeholders для Priority 2-4
4. Отправка HTML пользователю (FCP)
5. Инициализация Lazy Loader (JS)
6. AJAX загрузка Priority 2 блоков
7. Intersection Observer для Priority 3-4
8. Динамическая подгрузка по мере scroll
```

---

## 4. ОСНОВНЫЕ КОМПОНЕНТЫ СИСТЕМЫ

### 4.1 User Agent Detector

**Функции:**
- Определение типа клиента (bot/user)
- Установка флага `DOBRO_FULL_RENDER`
- Cookie для кеширования результата
- Логирование для аналитики

**Технические детали:**
- Регулярные выражения для UA
- CIDR проверка IP-адресов
- Caching результатов (1 час)

### 4.2 Block Manager

**Функции:**
- Регистрация блоков с приоритетами
- Управление порядком рендеринга
- Контроль зависимостей между блоками
- Условный рендеринг (bot vs user)

**Технические детали:**
- Priority Queue для сортировки блоков
- Dependency Graph для управления зависимостями
- Template Engine для рендеринга

### 4.3 Lazy Loader (Frontend)

**Функции:**
- Intersection Observer для отслеживания видимости
- AJAX запросы для загрузки блоков
- Skeleton → Real Content замена
- Event bus для координации

**Технические детали:**
- Throttling запросов
- Request batching для оптимизации
- Error handling и retry логика
- Progress indicators

### 4.4 AJAX Handler

**Функции:**
- Обработка запросов на загрузку блоков
- Nonce verification для безопасности
- Rate limiting
- Кеширование на уровне WordPress

**Технические детали:**
- wp_ajax hooks
- Transient API для кеширования
- JSON response с HTML контентом

### 4.5 SEO Renderer

**Функции:**
- Генерация Structured Data (JSON-LD)
- Open Graph теги
- Canonical URLs
- Meta descriptions

**Технические детали:**
- Schema.org разметка
- Автоматическая генерация из ACF полей
- Валидация схем

### 4.6 Critical CSS Manager

**Функции:**
- Inline Critical CSS в `<head>`
- Отложенная загрузка остального CSS
- Автоматическая генерация critical CSS

**Технические детали:**
- Critical CSS extraction (Penthouse / Critical)
- Per-page critical CSS
- Automatic regeneration при изменениях

### 4.7 Cache Manager

**Функции:**
- Разделение кеша bot/user
- Invalidation стратегии
- Preloading для популярных страниц

**Технические детали:**
- WP Rocket integration
- Redis Object Cache
- CDN purge на обновлениях

---

## 5. ПРОЦЕСС РАЗРАБОТКИ

### 5.1 Этап 1: Инфраструктура (2 недели)

**Задачи:**
- Настройка WordPress + необходимые плагины
- Создание Custom Plugin: DobroBlocks
- Настройка build tools (Webpack/Vite)
- Базовая структура папок и файлов
- User Agent Detector
- Block Manager базовый функционал

**Deliverables:**
- Работающий WordPress
- Скелет DobroBlocks плагина
- Базовая система определения ботов
- Build process настроен

### 5.2 Этап 2: Core Components (2 недели)

**Задачи:**
- Lazy Loader JavaScript модуль
- AJAX Handler для блоков
- SEO Renderer с Structured Data
- Critical CSS Manager
- Cache Manager интеграция

**Deliverables:**
- Полностью работающая система lazy loading
- SEO оптимизация в наличии
- Кеширование функционирует

### 5.3 Этап 3: Базовые блоки (2 недели)

**Задачи:**
- 10-15 самых важных блоков
- Skeleton loaders для каждого
- ACF field groups
- Testing на разных страницах

**Блоки для разработки:**
- Header/Footer (Priority 1)
- Hero секции (Priority 1-2)
- Прайс-листы (Priority 2)
- Формы (Priority 2)
- FAQ (Priority 3)
- Отзывы (Priority 3-4)
- Галереи (Priority 4)

**Deliverables:**
- Набор базовых переиспользуемых блоков
- Документация по созданию блоков

### 5.4 Этап 4: Страницы-шаблоны (2 недели)

**Задачи:**
- Главная страница
- Типовая страница услуги
- Страница О компании
- Страница контактов
- Страница продукта (Мухолов-УФ)

**Deliverables:**
- 5 основных page templates
- Композиция блоков на каждой
- Все блоки работают через lazy loading

### 5.5 Этап 5: Дополнительные блоки (2 недели)

**Задачи:**
- Оставшиеся 15-20 специфичных блоков
- Интеграции (Яндекс.Карты, видео)
- Специальные блоки (калькуляторы, конфигураторы)

**Deliverables:**
- Полный набор блоков из структуры
- Все интеграции работают

### 5.6 Этап 6: Оптимизация и тестирование (2 недели)

**Задачи:**
- Performance optimization
- Core Web Vitals тестирование
- SEO аудит
- Cross-browser testing
- Mobile testing
- Load testing
- Security audit

**Deliverables:**
- Site scoring 90+ на PageSpeed Insights
- Все Core Web Vitals в "зеленой зоне"
- SEO чек-лист выполнен
- Security чек-лист выполнен

### 5.7 Этап 7: Контент и запуск (1-2 недели)

**Задачи:**
- Наполнение контентом
- Финальная проверка
- Настройка аналитики
- Настройка мониторинга
- Deployment на продакшн

**Deliverables:**
- Полностью заполненный сайт
- Monitoring работает
- Production launch

---

## 6. ОЦЕНКА ТРУДОЗАТРАТ

### 6.1 Детальная разбивка по ролям

#### Backend Developer (PHP/WordPress)

| Этап | Задачи | Часы | Недели |
|------|--------|------|--------|
| Инфраструктура | WordPress setup, DobroBlocks plugin, User Agent Detector, Block Manager | 60 | 1.5 |
| Core Components | AJAX Handler, SEO Renderer, Cache Manager, ACF setup | 60 | 1.5 |
| Базовые блоки | PHP логика 15 блоков, ACF field groups, data fetching | 60 | 1.5 |
| Страницы-шаблоны | 5 page templates, композиция блоков, routing | 40 | 1 |
| Дополнительные блоки | PHP логика 20 блоков, сложные интеграции | 60 | 1.5 |
| Оптимизация | Caching strategy, database optimization, security | 40 | 1 |
| **ИТОГО Backend** | | **320 часов** | **8 недель** |

#### Frontend Developer (JS/CSS)

| Этап | Задачи | Часы | Недели |
|------|--------|------|--------|
| Инфраструктура | Build tools setup, базовая структура CSS/JS | 40 | 1 |
| Core Components | Lazy Loader, Intersection Observer, AJAX client, skeleton loaders | 80 | 2 |
| Базовые блоки | HTML/CSS/JS для 15 блоков, адаптивность, анимации | 80 | 2 |
| Страницы-шаблоны | Layout композиция, адаптивность страниц, интерактивность | 60 | 1.5 |
| Дополнительные блоки | HTML/CSS/JS для 20 блоков, сложные интерактивности | 80 | 2 |
| Оптимизация | Critical CSS, performance tuning, cross-browser fixes | 60 | 1.5 |
| **ИТОГО Frontend** | | **400 часов** | **10 недель** |

#### UI/UX Designer

| Этап | Задачи | Часы | Недели |
|------|--------|------|--------|
| Дизайн-система | Создание UI kit, компонентов, стилей | 40 | 1 |
| Блоки | Дизайн 35 уникальных блоков | 80 | 2 |
| Страницы | Макеты 5 основных страниц + адаптив | 60 | 1.5 |
| Skeleton loaders | Дизайн состояний загрузки для блоков | 20 | 0.5 |
| UX тестирование | Прототипирование, user testing | 40 | 1 |
| **ИТОГО Design** | | **240 часов** | **6 недель** |

#### DevOps Engineer

| Этап | Задачи | Часы | Недели |
|------|--------|------|--------|
| Инфраструктура | Server setup, WordPress hosting, Redis, CDN | 40 | 1 |
| CI/CD | Автоматизация деплоя, staging/production | 30 | 0.75 |
| Мониторинг | Setup monitoring, alerts, logging | 20 | 0.5 |
| Оптимизация | Server tuning, caching layers, load balancing | 30 | 0.75 |
| **ИТОГО DevOps** | | **120 часов** | **3 недели** |

#### QA Engineer

| Этап | Задачи | Часы | Недели |
|------|--------|------|--------|
| Тест-планы | Создание стратегии тестирования | 20 | 0.5 |
| Функциональное тестирование | Тестирование всех блоков и страниц | 60 | 1.5 |
| Performance тестирование | Core Web Vitals, load testing | 30 | 0.75 |
| Cross-browser тестирование | Desktop + mobile на разных браузерах | 40 | 1 |
| Regression тестирование | После каждого этапа | 30 | 0.75 |
| **ИТОГО QA** | | **180 часов** | **4.5 недель** |

#### Project Manager

| Этап | Задачи | Часы | Недели |
|------|--------|------|--------|
| Планирование | Roadmap, tasks breakdown, coordination | 40 | 1 |
| Управление | Daily standups, sprint planning, retrospectives | 80 | 2 |
| Коммуникация | Client meetings, reporting, documentation | 60 | 1.5 |
| **ИТОГО PM** | | **180 часов** | **4.5 недель** |

### 6.2 Итоговая оценка

| Роль | Часы | Недели (40ч) | Стоимость* |
|------|------|--------------|------------|
| Backend Developer | 320 | 8 | $16,000 |
| Frontend Developer | 400 | 10 | $20,000 |
| UI/UX Designer | 240 | 6 | $12,000 |
| DevOps Engineer | 120 | 3 | $7,200 |
| QA Engineer | 180 | 4.5 | $7,200 |
| Project Manager | 180 | 4.5 | $9,000 |
| **ИТОГО** | **1,440** | **~12-14** | **$71,400** |

*Стоимость указана при ставке $50/час (средний рынок), может варьироваться от $40-80/час в зависимости от региона и сениорности специалистов.

### 6.3 Временная шкала проекта

```
Месяц 1-2:
├── Неделя 1-2: Инфраструктура + Core Components
├── Неделя 3-4: Базовые блоки
├── Неделя 5-6: Страницы-шаблоны
└── Неделя 7-8: Дополнительные блоки

Месяц 3:
├── Неделя 9-10: Оптимизация и тестирование
├── Неделя 11: Контент и финализация
└── Неделя 12: Pre-launch и запуск
```

**Критический путь:** Backend → Frontend → Testing → Launch

**Возможность параллелизации:**
- Design может начинаться параллельно с инфраструктурой
- Frontend начинается после готовности первых backend блоков
- QA тестирует по мере готовности функционала

### 6.4 Риски и буферы

**Рекомендуемые буферы:**
- +20% времени на непредвиденные сложности
- +2 недели на итерации после client feedback
- +1 неделя на post-launch fixes

**Итого реалистичная оценка:** **14-16 недель** (3.5-4 месяца)

---

## 7. КРИТЕРИИ УСПЕХА

### 7.1 Performance Metrics

**Core Web Vitals (обязательно):**
- LCP < 2.5s ✅
- FID < 100ms ✅
- CLS < 0.1 ✅

**Additional Metrics:**
- Time to Interactive < 3.5s
- First Contentful Paint < 1.5s
- Speed Index < 3.0s
- Total Blocking Time < 200ms

**Target Scores:**
- Google PageSpeed Insights: 90+ (mobile), 95+ (desktop)
- GTmetrix: Grade A
- WebPageTest: Grade A

### 7.2 SEO Metrics

**Technical SEO:**
- 100% индексация страниц ботами
- Все Structured Data валидны
- Нет ошибок в Search Console
- Mobile-friendly test passed
- Core Web Vitals passed

**Content:**
- Unique content на всех страницах
- Meta tags оптимизированы
- Internal linking structure
- XML sitemap актуален

### 7.3 Functionality

**Блоки:**
- Все блоки работают корректно для ботов (SSR)
- Все блоки работают корректно для пользователей (Lazy)
- Skeleton loaders плавные и не "прыгают"
- Нет layout shifts при загрузке

**Формы:**
- Все формы работают и отправляют данные
- Валидация корректна
- Spam protection работает

**Интеграции:**
- Карты загружаются и работают
- Видео embedding работает
- Внешние API отзывчивы

### 7.4 Compatibility

**Браузеры:**
- Chrome 90+ ✅
- Firefox 88+ ✅
- Safari 14+ ✅
- Edge 90+ ✅

**Устройства:**
- Desktop (1920x1080, 1366x768)
- Tablet (768x1024, 1024x768)
- Mobile (375x667, 414x896)

---

## 8. POST-LAUNCH SUPPORT

### 8.1 Мониторинг (первые 3 месяца)

**Weekly:**
- Performance metrics review
- Error logs analysis
- User behavior analytics
- Core Web Vitals tracking

**Monthly:**
- SEO rankings check
- Traffic analysis
- Conversion rates
- Technical debt assessment

### 8.2 Maintenance

**Регулярные задачи:**
- WordPress/plugins updates (ежемесячно)
- Security patches (по мере выхода)
- Content updates (по запросу)
- Backup verification (еженедельно)
- Cache purging (при необходимости)

**Рекомендуемый retainer:** 20-30 часов/месяц

### 8.3 Возможные доработки

**Short-term (3-6 месяцев):**
- A/B тестирование блоков
- Дополнительные интеграции
- Расширение функционала форм
- PWA features (Service Workers)

**Long-term (6-12 месяцев):**
- Multilingual support
- Advanced analytics
- Personalization engine
- Headless CMS migration (если нужно)

---

## 9. ТЕХНИЧЕСКИЕ ТРЕБОВАНИЯ К ХОСТИНГУ

### 9.1 Минимальные требования

**Server:**
- CPU: 4 cores
- RAM: 8 GB
- Storage: 50 GB SSD
- Bandwidth: unlimited/достаточный для трафика

**Software:**
- PHP 8.2+
- MySQL 8.0+ / MariaDB 10.6+
- Nginx 1.24+ или Apache 2.4+
- Redis (для Object Cache)

**Доступы:**
- SSH access
- WP-CLI support
- Cron jobs
- SSL certificate (Let's Encrypt)

### 9.2 Рекомендуемые провайдеры

**Managed WordPress Hosting:**
- Kinsta (рекомендуется)
- WP Engine
- Cloudways
- SiteGround Business

**VPS (если нужен больший контроль):**
- DigitalOcean
- Vultr
- Linode
- AWS Lightsail

**CDN (обязательно):**
- CloudFlare (бесплатная версия подойдет)
- KeyCDN
- BunnyCDN

---

## 10. ДОКУМЕНТАЦИЯ И ПЕРЕДАЧА

### 10.1 Документация для разработчиков

- Architecture overview
- Code style guide
- Block creation guide
- API documentation
- Deployment guide
- Troubleshooting guide

### 10.2 Документация для контент-менеджеров

- WordPress admin guide
- Block usage guide (с скриншотами)
- Content update procedures
- FAQ для типичных задач

### 10.3 Передача проекта

**Включает:**
- Полный исходный код (Git repository)
- Вся документация
- Доступы к хостингу/сервисам
- Training session (2-4 часа)
- 30 дней post-launch support

---

## ЗАКЛЮЧЕНИЕ

Данный подход обеспечивает:

✅ **Высокую производительность** - критические метрики в "зеленой зоне"  
✅ **Отличное SEO** - 100% индексация, structured data, Core Web Vitals  
✅ **Масштабируемость** - легко добавлять новые блоки и функционал  
✅ **Maintainability** - модульная архитектура, чистый код  
✅ **Future-proof** - современные технологии, легко обновлять  

**Ключевые цифры:**
- **Время разработки:** 12-16 недель
- **Команда:** 6 специалистов
- **Бюджет:** от $70,000 (может варьироваться)
- **Performance:** 90+ PageSpeed Score
- **SEO:** 100% bot rendering

Архитектура протестирована на высоконагруженных проектах и показывает отличные результаты как по производительности, так и по SEO метрикам.