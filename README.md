Change the format of txt file to html. Double click and open in brouser
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HTML LESSONS</title>
<style>
/* 1. Цвета и шрифты */
:root {
  --bg: #f8f7fa;
  --panel: #fff;
  --text: #292633;
  --muted: #666271;
  --line: #e2dfe8;
  --violet: #7047c9;
  --purple-dark: #30234b;
  --orange: #9a581e;
  --blue: #365f92;
  --green: #237762;
  --radius: 8px;
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: 17px/1.65 Arial, sans-serif; }
h1,h2,h3,p { margin: 0; }
h1,h2,h3,.brand { font-family: 'Manrope', 'Segoe UI', Arial, sans-serif; line-height: 1.25; }
h1 { font-size: 38px; letter-spacing: -1px; }
h2 { font-size: 25px; }
h3 { font-size: 20px; }
button,input,textarea { font: inherit; }
button,.upload { cursor: pointer; }
button { color: inherit; }
a { color: var(--violet); }
small,.muted { font-size: 14px; color: var(--muted); }
code,pre,textarea,.num,.n { font-family: Consolas, 'Courier New', monospace; }
:focus-visible { outline: 3px solid #9875e8; outline-offset: 3px; }

/* 2. Шапка и боковое меню */
.site-header { position: sticky; top: 0; z-index: 5; display: flex; align-items: center; justify-content: space-between; gap: 24px; padding: 0 32px; min-height: 70px; background: white; border-bottom: 1px solid var(--line); }
.brand { display: flex; align-items: center; gap: 10px; font-size: 19px; letter-spacing: -.5px; font-weight: 750; white-space: nowrap; }
.logo { color: var(--violet); font: bold 25px Consolas, monospace; }
.header-nav { display: flex; align-items: center; gap: 24px; }
.header-nav button { padding: 20px 2px 17px; border: 0; border-bottom: 3px solid transparent; background: none; font-size: 15px; color: var(--muted); }
.header-nav button:hover,.header-nav button.active { color: var(--violet); border-bottom-color: var(--violet); }
.layout { display: grid; grid-template-columns: 252px minmax(0,1fr); min-height: calc(100vh - 70px); }
.sidebar { position: sticky; top: 70px; height: calc(100vh - 70px); overflow: auto; background: var(--purple-dark); color: #fff; padding: 30px 18px; display: flex; flex-direction: column; gap: 18px; }
.nav { display: grid; gap: 4px; }
.nav-label { padding: 0 12px; margin: 8px 0 3px; font-size: 12px; letter-spacing: 1.1px; color: #c9b9e3; text-transform: uppercase; font-weight: bold; }
.nav button { display: flex; align-items: flex-start; gap: 10px; width: 100%; border: 0; border-radius: 6px; background: transparent; padding: 11px 12px; text-align: left; color: #e9e0f5; font-size: 15px; line-height: 1.45; }
.nav button:hover,.nav button.active { background: #503a76; color: white; }
.nav button.active { box-shadow: inset 3px 0 #c9b5ff; }
.nav .num { color: #c9b9e3; font-size: 13px; min-width: 20px; margin-top: 2px; }
.nav .tick { margin-left: auto; color: #a4e1c6; }
.progress-box { margin-top: auto; padding: 18px 12px 0; border-top: 1px solid #5a496f; }
.progress-head { display: flex; justify-content: space-between; font-size: 14px; }
.progress-box small { color: #c9b9e3; }
.bar { height: 5px; background: #59466f; border-radius: 5px; overflow: hidden; margin: 12px 0 7px; }
.bar div { height: 100%; width: 0; background: #a9dbbf; transition: width .2s; }
.mobile-menu { display: none !important; }

/* 3. Главная страница */
main { min-width: 0; max-width: 1080px; width: 100%; margin: 0 auto; padding: 38px clamp(22px,4vw,60px) 48px; }
.hero { margin-bottom: 36px; padding: 4px 0 28px; border-bottom: 1px solid var(--line); }
.eyebrow { color: var(--violet); font-size: 14px; font-weight: 700; }
.hero h1 { margin: 12px 0; font-size: clamp(34px,4vw,48px); }
.hero p { color: var(--muted); max-width: 660px; }
.actions,.bottom { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 20px; }
.bottom { justify-content: space-between; padding-top: 20px; border-top: 1px solid var(--line); }
.btn { padding: 10px 17px; background: white; border: 1px solid #d8d3e3; border-radius: 6px; font-size: 15px; font-weight: 600; color: var(--violet); text-decoration: none; }
.btn:hover { background: #f1edf9; border-color: #a88bdc; }
.btn.primary { color: white; background: var(--violet); border-color: var(--violet); }
.btn.primary:hover { background: #5c35b2; }
.section { margin-bottom: 32px; }
.section-title { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; margin-bottom: 16px; }
.lesson-list { border-top: 1px solid var(--line); }
.lesson-list button { display: flex; align-items: center; gap: 16px; width: 100%; text-align: left; background: transparent; border: 0; border-bottom: 1px solid var(--line); padding: 18px 8px; }
.lesson-list button:hover { background: #f0ecf8; }
.lesson-list .n { color: var(--orange); min-width: 32px; font-size: 16px; font-weight: bold; }
.lesson-list button:nth-child(n+3) .n { color: var(--blue); }
.lesson-list strong,.lesson-list small { display: block; }
.lesson-list .right { margin-left: auto; color: var(--muted); font-size: 14px; white-space: nowrap; }
.resources { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
.resource { border-top: 2px solid var(--line); padding-top: 15px; }
.resource:first-child { border-color: #e0b47c; }
.resource:last-child { border-color: #8bbda9; }
.resource p { color: var(--muted); font-size: 15px; margin: 6px 0 12px; }
.card { min-width: 0; background: var(--panel); border: 1px solid var(--line); border-radius: var(--radius); padding: 26px; }

/* 4. Уроки и примеры кода */
.lesson-heading { margin-bottom: 22px; }
.lesson-heading h1 { margin: 8px 0; }
.lesson-heading p { color: var(--muted); }
.tabs { display: flex; gap: 25px; flex-wrap: wrap; border-bottom: 1px solid var(--line); margin-bottom: 26px; }
.tabs button { padding: 10px 1px; border: 0; border-bottom: 3px solid transparent; margin-bottom: -1px; background: transparent; font-size: 16px; color: var(--muted); }
.tabs button:hover,.tabs button.active { color: var(--violet); border-bottom-color: var(--violet); font-weight: 600; }
.tabs [data-tab=practice].active { color: var(--green); border-color: var(--green); }
.tabs [data-tab=case].active { color: var(--orange); border-color: #c58a40; }
.theory { padding: 0; border: 0; background: transparent; }
.theory p { margin: 0 0 16px; }
.theory ul,.requirements { padding-left: 23px; margin: 15px 0 24px; }
.theory li,.requirements li { margin: 9px 0; }
.case-card { border-left: 4px solid #d5a162; }
.codebox,.editor,.preview { border: 1px solid #d8d3e3; border-radius: 6px; overflow: hidden; min-width: 0; }
.codebox { margin: 12px 0 22px; background: #272633; }
.code-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; background: #eeedf2; min-height: 46px; padding: 9px 14px; font-size: 14px; color: #555062; }
.code-head button { border: 0; background: transparent; color: var(--violet); font-size: 14px; }
pre { margin: 0; padding: 18px; overflow: auto; color: #f1eafa; font-size: 15px; line-height: 1.65; }

/* 5. Редактор, практика и видео */
.workspace { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 14px; margin: 20px 0; }
.editor-tabs { display: flex; gap: 4px; padding: 5px 10px; min-height: 46px; background: #eeedf2; }
.editor-tabs button { border: 0; border-bottom: 2px solid transparent; padding: 6px 12px; background: transparent; font: bold 14px Consolas,monospace; color: var(--muted); }
.editor-tabs [data-lang=html].active { border-color: var(--orange); color: var(--orange); }
.editor-tabs [data-lang=css].active { border-color: var(--blue); color: var(--blue); }
textarea { display: block; width: 100%; min-height: 300px; padding: 15px; border: 0; resize: vertical; background: #272633; color: #f1eafa; font-size: 15px; line-height: 1.6; tab-size: 2; }
iframe { display: block; width: 100%; height: 300px; background: white; border: 0; }
.btn[data-check] { background: var(--green); border-color: var(--green); color: white; }
.btn[data-check]:hover { background: #195f4d; }
.feedback { margin-top: 18px; padding: 12px 15px; border-left: 3px solid var(--violet); background: #eeebf7; }
.feedback.ok { color: #195f4d; background: #edf6f1; border-color: var(--green); }
.feedback.bad { color: #923d3b; background: #fcf0ed; border-color: #b55248; }
.video-box { aspect-ratio: 16/9; min-height: 200px; display: grid; place-items: center; background: #f0edf5; text-align: center; padding: 20px; border: 1px dashed #c9c0d6; border-radius: 6px; overflow: hidden; }
.play { font-size: 34px; color: var(--violet); margin-bottom: 10px; }
.video-box video { width: 100%; max-height: 500px; }
.upload { display: inline-block; }
.upload input { position: absolute; width: 1px; height: 1px; opacity: 0; }
.upload:focus-within { outline: 3px solid #9875e8; }
.video-note { margin-top: 12px; color: var(--muted); font-size: 14px; }
.hidden { display: none !important; }

/* 6. Мини-тест */
.quiz-item { margin: 0 0 18px; padding: 16px 22px; }
.quiz-item legend { font-weight: 600; padding: 0 6px; }
.option { display: flex; align-items: flex-start; gap: 10px; padding: 8px 10px; border-radius: 4px; cursor: pointer; }
.option:hover { background: #f3effa; }
.option input { accent-color: var(--violet); margin-top: 7px; flex-shrink: 0; }
.quiz-note { font-size: 15px; margin-top: 10px; }
.quiz-item.correct { border-color: var(--green); }
.quiz-item.wrong { border-color: #b55248; }
.quiz-item.correct .quiz-note { color: var(--green); }
.quiz-item.wrong .quiz-note { color: #923d3b; }

/* 7. Уровни сложности */
.level-list { display: grid; gap: 12px; margin: 16px 0 28px; }
.level-row { display: flex; align-items: center; gap: 16px; padding: 17px 20px; background: white; border: 1px solid var(--line); border-left: 4px solid var(--green); border-radius: 6px; }
.level-row:nth-child(2) { border-left-color: #c58a40; }
.level-row:nth-child(3) { border-left-color: var(--violet); }
.level-row > div { flex: 1; }
.level-row p { margin-top: 4px; font-size: 14px; color: var(--muted); }
.level-row .status { font-size: 14px; color: var(--muted); }
.level-row.locked { background: #f0eef3; }
button:disabled { cursor: not-allowed; opacity: .55; }
.nav button:disabled { color: #c9b9e3; }
.nav button:disabled:hover,.lesson-list button:disabled:hover { background: transparent; }
.quiz-heading { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; margin-bottom: 18px; }
#quizResult { scroll-margin-top: 85px; }
@media(max-width:700px) { .level-row { flex-wrap: wrap; padding: 14px; } }
/* 8. Адаптация под телефон */
@media(max-width:1000px) { .layout { grid-template-columns: 220px minmax(0,1fr); } .workspace { grid-template-columns: 1fr; } }
@media(max-width:700px) {
  .site-header { min-height: 60px; padding: 0 15px; gap: 12px; }
  .header-nav { display: none; }
  .mobile-menu { display: inline-flex !important; }
  .layout { display: block; min-height: calc(100vh - 60px); }
  .sidebar { display: none; position: static; height: auto; padding: 15px; }
  .sidebar.open { display: flex; }
  main { padding: 26px 17px 36px; }
  h1 { font-size: 31px; }
  .card { padding: 17px; }
  .theory { padding: 0; }
  .tabs { gap: 18px; }
  .resources { grid-template-columns: 1fr; gap: 18px; }
  .lesson-list .right { display: none; }
  .lesson-list button { gap: 8px; }
  .section-title { flex-wrap: wrap; gap: 4px; }
}
</style>
</head>
<body>

<header class="site-header">
  <div class="brand"><span class="logo">&lt;/&gt;</span> HTML LESSONS</div>
  <nav class="header-nav" aria-label="Быстрая навигация">
    <button data-home>Главная</button><button data-lesson="0">Уроки</button><button data-lab>Редактор</button><button data-quiz>Уровни и тест</button>
  </nav>
  <button class="btn mobile-menu" id="menuButton" aria-expanded="false" aria-controls="sidebar">Меню</button>
</header>
<div class="layout">
  <aside class="sidebar" id="sidebar">
    <nav class="nav" aria-label="Меню" id="mainNav"></nav>
    <div class="progress-box"><div class="progress-head"><span>Прогресс</span><span id="percent">0%</span></div><div class="bar" role="progressbar" aria-label="Прогресс" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0"><div id="progress"></div></div><small id="progressText">0 из 5 уроков</small></div>
  </aside>
  <main id="main"><div id="screen"></div></main>
</div>
<script>
// 1. Содержание пяти уроков. Каждый урок: теория, практика и кейс.
const lessons = [
{type:'HTML',title:'Основы HTML',desc:'Документ, теги, текст и списки',video:true,
 theory:'HTML — язык разметки. Теги задают структуру, атрибуты уточняют свойства элементов. Вложенные теги образуют дерево документа.',
 points:['<!DOCTYPE html> включает современный режим HTML. <html lang="ru"> задаёт язык документа.','<head> содержит настройки: <meta charset="UTF-8"> и <title> — название вкладки. <body> содержит видимую страницу.','<h1> — главный заголовок, <h2> — подзаголовок, <p> — абзац. <strong> выделяет важный текст, <em> — смысловой акцент.','<ul> — маркированный список, <ol> — нумерованный. Каждый пункт — <li>.','Парные теги закрываются: <p>Текст</p>. Соблюдай порядок вложенности. <br> и <img> не требуют закрывающего тега.'],
 html:`<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Мой сайт</title>
</head>
<body>
  <h1>Мои увлечения</h1>
  <p>Я изучаю <strong>HTML</strong>.</p>
  <ul>
    <li>Дизайн</li>
    <li>Программирование</li>
  </ul>
</body>
</html>`,css:'',
 practice:{title:'Первый документ',requirements:['Добавь h1 и p с текстом.','Создай ul с двумя непустыми li.'],html:'<!-- Напиши HTML -->',css:'',checks:[['Заголовок и абзац',d=>text(d,'h1')&&text(d,'p')],['Два пункта списка',d=>count(d,'ul > li')>=2]]},
 case:{title:'Страница школьного клуба',story:'Школьный клуб просит сделать страницу о своих занятиях.',requirements:['Добавь название клуба в h1 и описание в p.','Создай два подзаголовка h2: занятия и расписание (названия можно менять).','Добавь список ul минимум из трёх занятий и список ol минимум из двух шагов записи.'],html:'<h1></h1>\n<p></p>\n',css:'',checks:[['Название и описание',d=>text(d,'h1')&&text(d,'p')],['Два подзаголовка',d=>count(d,'h2')>=2],['Списки занятий и записи',d=>count(d,'ul > li')>=3&&count(d,'ol > li')>=2]]}},
{type:'HTML',title:'Ссылки, медиа и формы',desc:'Атрибуты, навигация, семантика и ввод',
 theory:'Атрибуты пишутся в открывающем теге. Семантические элементы помогают браузерам и пользователям понимать назначение частей страницы.',
 points:['<a href="адрес">Текст</a> создаёт ссылку. href="#about" ведёт к элементу с id="about".','<img src="photo.jpg" alt="Описание"> добавляет изображение; alt передаёт смысл изображения, если оно недоступно.','<header>, <nav>, <main>, <section>, <article>, <footer> описывают структуру. <div> — универсальный контейнер.','<form> объединяет поля. <label for="email"> связывает подпись с input id="email". type="email" проверяет формат, required делает поле обязательным.','<button type="submit"> отправляет форму. Для реальной обработки данных нужен сервер или JavaScript.'],
 html:`<header><h1>Клуб</h1></header>
<nav><a href="#join">Записаться</a></nav>
<main>
  <section id="join">
    <h2>Регистрация</h2>
    <form>
      <label for="email">Email</label>
      <input id="email" type="email" required>
      <button type="submit">Записаться</button>
    </form>
  </section>
</main>
<footer>2026</footer>`,css:'',
 practice:{title:'Ссылка и форма',requirements:['Создай ссылку a с непустым href и текстом.','Создай form с input type="email" required, связанной подписью label и кнопкой submit.'],html:'<a href=""></a>\n<form>\n\n</form>',css:'',checks:[['Ссылка',d=>text(d,'a[href]:not([href=""])')],['Поле email и подпись',d=>field(d,'form input[type="email"][required]')],['Кнопка отправки',d=>text(d,'form button[type="submit"]')]]},
 case:{title:'Регистрация на мастер-класс',story:'Организатору нужна страница мероприятия с формой регистрации.',requirements:['Используй header с h1, main и footer с текстом.','Добавь nav со ссылкой #signup и section id="signup".','Внутри section создай form с обязательными полями имени (type="text") и email, подписями label и кнопкой submit.'],html:'<header></header>\n<nav></nav>\n<main>\n  <section id="signup"></section>\n</main>\n<footer></footer>',css:'',checks:[['Структура',d=>text(d,'header h1')&&!!d.querySelector('main')&&text(d,'footer')],['Навигация',d=>text(d,'nav a[href="#signup"]')&&!!d.querySelector('section#signup')],['Поля формы',d=>field(d,'#signup form input[type="text"][required]')&&field(d,'#signup form input[type="email"][required]')&&text(d,'#signup form button[type="submit"]')]]}},
{type:'CSS',title:'Основы CSS',desc:'Селекторы, цвета и шрифты',video:true,
 theory:'CSS управляет внешним видом HTML. Правило состоит из селектора и блока свойств. CSS можно подключить через <link rel="stylesheet" href="style.css"> или тег <style>. Здесь редактор подключает стили автоматически.',
 points:['h1 { color: purple; } — селектор тега; .card — селектор класса; #title — селектор идентификатора.','color — цвет текста, background-color — фон. Цвета можно задавать именем, HEX (#6940c7) или rgb().','font-family — шрифт, font-size — размер, font-weight — насыщенность, text-align — выравнивание.','px — пиксели CSS, rem — единица относительно размера шрифта корневого элемента, % — относительная величина.','Каскад: при одинаковой важности и специфичности позднее правило побеждает. ID обычно специфичнее класса, класс — тега.'],
 html:'<h1 class="title">Мой блог</h1>\n<p>Изучаю CSS.</p>',css:'.title {\n  color: #6940c7;\n  font-size: 32px;\n  text-align: center;\n}\nbody { font-family: Arial, sans-serif; background-color: #f0ebff; }',
 practice:{title:'Оформление заголовка',requirements:['Для h1 задай любой color, font-size: 32px и text-align: center.','Для body задай любой background-color.'],html:'<h1>Мой сайт</h1>\n<p>Изучаю CSS.</p>',css:'h1 {\n\n}\nbody {\n\n}',checks:[['Цвет и размер заголовка',(d,c)=>rule(c,'h1','color')&&rule(c,'h1','font-size','32px')],['Выравнивание и фон',(d,c)=>rule(c,'h1','text-align','center')&&rule(c,'body','background-color')]]},
 case:{title:'Афиша мероприятия',story:'Нужно оформить яркую афишу школьного фестиваля.',requirements:['Добавь текст в h1, p и button.','Для .poster задай background-color и font-family.','Для h1 задай цвет, размер 36px и выравнивание по центру.','Для button задай цвет текста и фон.'],html:'<section class="poster">\n  <h1></h1>\n  <p></p>\n  <button></button>\n</section>',css:'.poster { }\nh1 { }\nbutton { }',checks:[['Содержание афиши',d=>['h1','p','button'].every(s=>text(d,'.poster '+s))],['Стиль афиши',(d,c)=>rule(c,'.poster','background-color')&&rule(c,'.poster','font-family')],['Заголовок',(d,c)=>rule(c,'h1','color')&&rule(c,'h1','font-size','36px')&&rule(c,'h1','text-align','center')],['Кнопка',(d,c)=>rule(c,'button','color')&&rule(c,'button','background-color')]]}},
{type:'CSS',title:'Расположение элементов',desc:'Box model, Flexbox и Grid',
 theory:'Каждый элемент — прямоугольная область. Flexbox удобен для одномерного расположения, Grid — для сеток по строкам и столбцам.',
 points:['Box model: content — содержимое, padding — внутренний отступ, border — рамка, margin — внешний отступ.','box-sizing: border-box включает padding и border в заданные width и height. border-radius скругляет углы.','display: flex включает Flexbox. justify-content распределяет элементы по главной оси, align-items — по поперечной. flex-direction меняет направление.','gap задаёт расстояние между элементами; flex-wrap: wrap переносит элементы на новую строку.','display: grid включает сетку. grid-template-columns: repeat(2, 1fr) создаёт две равные колонки. 1fr — доля свободного пространства.'],
 html:'<div class="row">\n  <article>HTML</article>\n  <article>CSS</article>\n</div>',css:'.row { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; }\narticle { background: #ede9fe; padding: 20px; border: 1px solid #a78bfa; border-radius: 12px; }',
 practice:{title:'Flexbox',requirements:['Для .row задай display: flex, gap: 16px, justify-content: center.','Для article задай padding: 20px и любой border-radius.'],html:'<div class="row">\n  <article>HTML</article>\n  <article>CSS</article>\n</div>',css:'.row { }\narticle { }',checks:[['Flexbox',(d,c)=>rule(c,'.row','display','flex')&&rule(c,'.row','gap','16px')&&rule(c,'.row','justify-content','center')],['Отступы и углы',(d,c)=>rule(c,'article','padding','20px')&&rule(c,'article','border-radius')]]},
 case:{title:'Каталог товаров',story:'Магазину нужен каталог из четырёх карточек товаров в две колонки.',requirements:['В .grid создай минимум четыре article с h2 и p в каждой карточке.','Для .grid задай display: grid, две равные колонки и gap: 12px.','Для article задай padding, border-radius и background-color.'],html:'<div class="grid">\n  <article></article>\n</div>',css:'.grid { }\narticle { }',checks:[['Четыре карточки',d=>[...d.querySelectorAll('.grid > article')].filter(x=>text(x,'h2')&&text(x,'p')).length>=4],['Сетка',(d,c)=>rule(c,'.grid','display','grid')&&(rule(c,'.grid','grid-template-columns','repeat(2,1fr)')||rule(c,'.grid','grid-template-columns','1fr 1fr'))&&rule(c,'.grid','gap','12px')],['Оформление карточек',(d,c)=>['padding','border-radius','background-color'].every(p=>rule(c,'article',p))]]}},
{type:'HTML + CSS',title:'Адаптивный сайт',desc:'Медиа-запросы, hover и финальный проект',
 theory:'Адаптивный сайт меняет расположение элементов под ширину экрана. Сначала создаётся структура HTML, затем стили и правила для маленьких экранов.',
 points:['<meta name="viewport" content="width=device-width, initial-scale=1"> задаёт корректный масштаб страницы на телефоне.','max-width ограничивает ширину. width: 100% позволяет элементу занимать доступное место.','@media (max-width: 600px) { ... } применяет вложенные правила на экранах до 600 CSS-пикселей.',':hover — состояние при наведении, :focus-visible — видимый фокус клавиатуры. transition задаёт плавность изменения свойств.','Используй читаемый текст, контрастные цвета и подписи полей. Проверь страницу в узком и широком окне.'],
 html:'<main class="grid">\n  <article>Проект 1</article>\n  <article>Проект 2</article>\n</main>\n<button>Подробнее</button>',css:'.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }\narticle { padding: 20px; background: #ede9fe; }\nbutton { padding: 12px; transition: background-color .2s; }\nbutton:hover { background-color: #c4b5fd; }\n@media (max-width: 600px) {\n  .grid { grid-template-columns: 1fr; }\n}',
 practice:{title:'Мобильная сетка',requirements:['Для .grid задай display: grid и две равные колонки.','В @media (max-width: 600px) для .grid задай grid-template-columns: 1fr.','Добавь background-color для button:hover.'],html:'<div class="grid"><p>Один</p><p>Два</p></div>\n<button>Подробнее</button>',css:'.grid { }\nbutton:hover { }\n@media (max-width: 600px) {\n  .grid { }\n}',checks:[['Две колонки',(d,c)=>rule(c,'.grid','display','grid')&&(rule(c,'.grid','grid-template-columns','1fr 1fr')||rule(c,'.grid','grid-template-columns','repeat(2,1fr)'))],['Мобильная версия',(d,c)=>mediaRule(c,'.grid','grid-template-columns','1fr')],['Эффект наведения',(d,c)=>rule(c,'button:hover','background-color')]]},
 case:{title:'Сайт-портфолио',story:'Создай личное портфолио с проектами и контактами для заказчиков.',requirements:['Добавь header с h1 и p, main, footer с текстом.','В .grid создай две карточки article с h2, p и button.','Для .grid задай display: grid, две равные колонки и gap. Для article — padding, фон и скругление.','В @media (max-width: 600px) переключи .grid на одну колонку. Добавь button:hover с цветом фона.'],html:'<header></header>\n<main class="grid">\n  <article></article>\n</main>\n<footer></footer>',css:'.grid { }\narticle { }\nbutton:hover { }\n@media (max-width: 600px) {\n  .grid { }\n}',checks:[['Структура портфолио',d=>text(d,'header h1')&&text(d,'header p')&&!!d.querySelector('main')&&text(d,'footer')],['Карточки проектов',d=>[...d.querySelectorAll('.grid > article')].filter(x=>['h2','p','button'].every(s=>text(x,s))).length>=2],['Сетка и дизайн',(d,c)=>rule(c,'.grid','display','grid')&&(rule(c,'.grid','grid-template-columns','1fr 1fr')||rule(c,'.grid','grid-template-columns','repeat(2,1fr)'))&&rule(c,'.grid','gap')&&['padding','background-color','border-radius'].every(p=>rule(c,'article',p))],['Адаптивность и hover',(d,c)=>mediaRule(c,'.grid','grid-template-columns','1fr')&&rule(c,'button:hover','background-color')]]}}
];
// 2. Уровни и тесты. answer — номер правильного варианта (от 0 до 2).
// В каждом уровне четыре вопроса. Для перехода нужны три правильных ответа.
const passingScore = 3;
const levels = [
  {
    name: 'Начальный', topics: 'Основы HTML', lessonIds: [0, 1],
    questions: [
      { question: 'Какой тег содержит видимое содержимое страницы?', options: ['<head>', '<body>', '<title>'], answer: 1, explanation: 'Видимые элементы находятся внутри <body>.' },
      { question: 'Как создать маркированный список?', options: ['<ul> с <li>', '<ol> с <li>', '<p> с <li>'], answer: 0, explanation: '<ul> создаёт маркированный список, а <li> — его пункты.' },
      { question: 'Какой атрибут задаёт адрес ссылки?', options: ['src', 'alt', 'href'], answer: 2, explanation: 'Атрибут href у элемента <a> задаёт адрес ссылки.' },
      { question: 'Как сделать поле формы обязательным?', options: ['placeholder', 'required', 'name'], answer: 1, explanation: 'Атрибут required требует заполнения поля.' }
    ]
  },
  {
    name: 'Средний', topics: 'CSS, Flexbox и Grid', lessonIds: [2, 3],
    questions: [
      { question: 'Как выбрать элементы с классом card?', options: ['#card', '.card', 'card'], answer: 1, explanation: 'Точка перед именем обозначает CSS-класс.' },
      { question: 'Какое свойство задаёт внутренний отступ?', options: ['margin', 'gap', 'padding'], answer: 2, explanation: 'padding задаёт расстояние между содержимым и границей элемента.' },
      { question: 'Как включить Flexbox?', options: ['display: flex', 'display: grid', 'position: flex'], answer: 0, explanation: 'display: flex превращает элемент во flex-контейнер.' },
      { question: 'Как создать две равные колонки Grid?', options: ['grid-template-rows: 1fr 1fr', 'grid-template-columns: 1fr 1fr', 'grid-template-columns: 1fr'], answer: 1, explanation: 'Два значения 1fr в grid-template-columns задают две равные доли доступной ширины.' }
    ]
  },
  {
    name: 'Продвинутый', topics: 'Адаптивный сайт', lessonIds: [4],
    questions: [
      { question: 'Когда действует @media (max-width: 600px)?', options: ['При ширине больше 600px', 'Только при 600px', 'При ширине до 600px включительно'], answer: 2, explanation: 'max-width задаёт верхнюю границу ширины области просмотра.' },
      { question: 'Как переключить Grid на одну колонку?', options: ['grid-template-columns: 1fr', 'grid-template-columns: 1fr 1fr', 'grid-template-rows: 1fr'], answer: 0, explanation: 'Одно значение в grid-template-columns создаёт одну явную колонку.' },
      { question: 'Какой псевдокласс применяется при наведении курсора?', options: [':focus-visible', ':hover', ':active'], answer: 1, explanation: ':hover применяется, когда указатель находится над элементом.' },
      { question: 'Что помогает ограничить ширину блока, сохранив адаптивность?', options: ['min-width: 900px', 'width: 900px', 'width: 100%; max-width: 900px'], answer: 2, explanation: 'width: 100% позволяет блоку уменьшаться, а max-width ограничивает максимальную ширину.' }
    ]
  }
];

// Определяем, к какому уровню относится урок.
function lessonLevel(id) {
  return levels.findIndex(level => level.lessonIds.includes(id));
}
// 3. Проверка HTML и CSS. Проверяются конкретные условия, а не внешний вид.
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,x=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[x]));
const text=(d,s)=>[...d.querySelectorAll(s)].some(x=>x.textContent.trim());
const count=(d,s)=>[...d.querySelectorAll(s)].filter(x=>x.textContent.trim()).length;
function field(d,s){return [...d.querySelectorAll(s)].some(x=>x.id&&[...d.querySelectorAll('label')].some(l=>l.htmlFor===x.id&&l.textContent.trim())||x.closest('label')?.textContent.trim())}
function rules(css){try{const sheet=new CSSStyleSheet();sheet.replaceSync(css);return [...sheet.cssRules]}catch{return []}}
const norm=s=>s.trim().replace(/\s*,\s*/g,',').replace(/\s+/g,' ');
function matchRule(rs,s,p,v){return rs.some(r=>r.selectorText?.split(',').map(x=>x.trim()).includes(s)&&r.style?.getPropertyValue(p).trim()&&(v===undefined||norm(r.style.getPropertyValue(p))===norm(v)))}
function rule(c,s,p,v){return matchRule(rules(c),s,p,v)}
function mediaRule(c,s,p,v){return rules(c).some(r=>r.conditionText&&r.conditionText.replace(/\s/g,'')==='(max-width:600px)'&&matchRule([...r.cssRules],s,p,v))}
// 4. Прогресс. localStorage сохраняет код, результаты и открытые уровни.
const storageKey = 'html-lessons-levels-v1';
let saved = { drafts: {}, done: {}, answers: [{}, {}, {}], scores: [null, null, null], unlocked: 0, passed: [false, false, false] };
try {
  const previous = JSON.parse(localStorage.getItem(storageKey));
  if (previous && previous.answers && previous.passed) saved = previous;
  else {
    // Переносим задания из предыдущей версии, если браузер их сохранил.
    const old = JSON.parse(localStorage.getItem('html-lessons-v3'));
    if (old?.drafts) saved.drafts = old.drafts;
    if (old?.done) saved.done = old.done;
  }
} catch { /* Если хранилище недоступно, сайт работает без сохранения. */ }
function store() {
  try { localStorage.setItem(storageKey, JSON.stringify(saved)); } catch {}
}
let current = -1, tab = 'theory', lang = 'html', videoURL = '';
let selectedLevel = saved.unlocked;
function complete(i) {
  return !!(saved.done[i + '-practice'] && saved.done[i + '-case']);
}
function canOpenLesson(i) {
  return lessonLevel(i) <= saved.unlocked;
}
function lessonLink(l, i) {
  const locked = !canOpenLesson(i);
  return `<button data-lesson="${i}" ${locked ? 'disabled' : ''} class="${current===i?'active':''}">
    <span class="num">0${i+1}</span><span>${esc(l.title)}</span>
    ${locked ? '<span class="tick">🔒</span>' : complete(i) ? '<span class="tick">✓</span>' : ''}</button>`;
}
function nav() {
  const groups = levels.map((level, i) => `
    <div class="nav-label">${esc(level.name)} ${i > saved.unlocked ? '· закрыт' : ''}</div>
    ${level.lessonIds.map(id => lessonLink(lessons[id], id)).join('')}`).join('');
  $('mainNav').innerHTML = `<button data-home class="${current===-1?'active':''}">Главная</button>${groups}
    <div class="nav-label">Практика</div><button data-lab class="${current===-2?'active':''}">Редактор кода</button>
    <button data-quiz class="${current===-3?'active':''}">Уровни и тест</button>`;
  document.querySelectorAll('.header-nav button').forEach(b => b.classList.toggle('active', current===-1?'home'in b.dataset:current===-2?'lab'in b.dataset:current===-3?'quiz'in b.dataset:'lesson'in b.dataset));
  const n = lessons.filter((_, i) => complete(i)).length;
  const p = n * 20;
  $('percent').textContent = p + '%';
  $('progress').style.width = p + '%';
  $('progress').parentElement.setAttribute('aria-valuenow', p);
  $('progressText').textContent = n + ' из 5 уроков · ' + saved.passed.filter(Boolean).length + ' из 3 тестов';
}
function releaseVideo(){if(videoURL){URL.revokeObjectURL(videoURL);videoURL=''}}
function go(i,t='theory'){if(i>=0&&!canOpenLesson(i))return;releaseVideo();current=i;tab=t;lang=i>=2?'css':'html';$('sidebar').classList.remove('open');$('menuButton').setAttribute('aria-expanded','false');render();window.scrollTo(0,0)}
function key(){return current===-2?'lab':current+'-'+tab}
function task(){return current===-2?{html:'<h1>Мой сайт</h1>',css:'h1 { color: #6940c7; }'}:lessons[current][tab]}
function draft(){const k=key(),t=task();return saved.drafts[k]??(saved.drafts[k]={html:t.html,css:t.css})}
// 5. Экраны сайта.
// Карточки уровней показывают статус и дают доступ только к открытым тестам.
function levelList() {
  return `<div class="level-list">${levels.map((level, i) => {
    const locked = i > saved.unlocked;
    const status = locked ? 'Закрыт' : saved.passed[i] ? 'Пройден' : 'Доступен';
    return `<div class="level-row ${locked?'locked':''}">
      <span class="eyebrow">0${i+1}</span><div><h3>${esc(level.name)}</h3><p>${esc(level.topics)} · ${level.lessonIds.length} ${level.lessonIds.length===1?'урок':'урока'} · 4 вопроса</p><span class="status">${status}</span></div>
      <button class="btn" data-level="${i}" ${locked?'disabled':''}>${locked?'Закрыт':saved.passed[i]?'Повторить тест':'К тесту →'}</button>
    </div>`;
  }).join('')}</div>`;
}
function home() {
  const next = lessons.findIndex((_, i) => canOpenLesson(i) && !complete(i));
  const allPassed = saved.passed.every(Boolean);
  return `<section class="hero"><div class="eyebrow">HTML LESSONS</div><h1>Основы HTML и CSS</h1><p>5 уроков, 3 уровня сложности. Для перехода на следующий уровень нужно правильно ответить минимум на 3 из 4 вопросов.</p>
    <div class="actions">${next>=0?`<button class="btn primary" data-lesson="${next}">${next===0?'Начать обучение':'Продолжить обучение'} →</button>`:`<button class="btn primary" data-quiz>${allPassed?'Результаты':'Пройти тест'} →</button>`}</div></section>
    <section class="section"><h2>Уровни сложности</h2>${levelList()}</section>
    <section class="section"><div class="section-title"><h2>Программа курса</h2><small>5 уроков</small></div><div class="lesson-list">${lessons.map((l,i)=>`<button data-lesson="${i}" ${!canOpenLesson(i)?'disabled':''}><span class="n">0${i+1}</span><div><strong>${esc(l.title)}</strong><small>${esc(l.desc)}</small></div><span class="right">${!canOpenLesson(i)?'Закрыт':complete(i)?'Пройдено':esc(l.type)+' →'}</span></button>`).join('')}</div></section>
    <section class="resources"><div class="resource"><h3>Редактор кода</h3><p>Пиши HTML и CSS, проверяй результат.</p><button class="btn" data-lab>Открыть редактор</button></div><div class="resource"><h3>Мини-тесты</h3><p>Пройдено ${saved.passed.filter(Boolean).length} из 3 уровней.</p><button class="btn" data-quiz>К тестам</button></div></section>`;
}
function codeBox(code,filename,which){return `<div class="codebox"><div class="code-head"><span>${filename}</span><button data-copy="${which}">Копировать</button></div><pre>${esc(code)}</pre></div>`}
function theory(l){return `<article class="card theory"><p>${esc(l.theory)}</p><ul>${l.points.map(p=>`<li>${esc(p)}</li>`).join('')}</ul><h3>Пример</h3>${codeBox(l.html,'index.html','html')}${l.css?codeBox(l.css,'style.css','css'):''}<div class="actions"><button class="btn primary" data-tab="practice">К практике →</button><button class="btn" data-example>Пример в редакторе</button></div></article>`}
function workspace(){const d=draft();return `<div class="workspace"><div class="editor"><div class="editor-tabs"><button data-lang="html" class="${lang==='html'?'active':''}">HTML</button><button data-lang="css" class="${lang==='css'?'active':''}">CSS</button></div><textarea id="editor" aria-label="Редактор ${lang.toUpperCase()}" spellcheck="false">${esc(d[lang])}</textarea></div><div class="preview"><div class="code-head">Результат</div><iframe id="preview" title="Результат кода" sandbox></iframe></div></div><div class="actions"><button class="btn primary" data-run>Запустить</button>${current>=0?'<button class="btn" data-check>Проверить</button>':''}<button class="btn" data-reset>Сбросить</button></div><div id="feedback" role="status" class="feedback hidden"></div>`}
function exercise(){const t=task();return `<article class="card ${tab==='case'?'case-card':''}"><h2>${esc(t.title)}</h2>${t.story?`<p style="margin-top:12px">${esc(t.story)}</p>`:''}<ul class="requirements">${t.requirements.map(r=>`<li>${esc(r)}</li>`).join('')}</ul>${workspace()}${saved.done[key()]?'<small>✓ Задание засчитано</small>':''}</article>`}
function video(){return `<div class="card"><div class="video-box" id="videoBox"><div><div class="play">▶</div><h3>Видеоурок</h3><p class="muted">Добавь MP4 или WebM.</p></div></div><div class="actions"><label class="btn upload">Выбрать видео<input id="videoFile" type="file" accept="video/*"></label></div><p class="video-note">Видео не включено. Выбранный файл доступен до смены раздела.</p></div>`}
// Отображаем четыре вопроса выбранного уровня.
function quizPage() {
  const level = levels[selectedLevel];
  return `<div class="lesson-heading"><h1>Уровни и тест</h1><p>Для перехода нужно набрать 3 из 4 баллов.</p></div>
    ${levelList()}<div class="quiz-heading"><h2>Тест: ${esc(level.name)}</h2><small>4 вопроса · 4 балла</small></div>
    <form id="quizForm">${level.questions.map((q,i)=>`<fieldset class="card quiz-item" id="q${i}"><legend>${i+1}. ${esc(q.question)}</legend>
      ${q.options.map((option,j)=>`<label class="option"><input type="radio" name="q${i}" value="${j}" ${saved.answers[selectedLevel][i]===j?'checked':''} required><span>${esc(option)}</span></label>`).join('')}
      <div class="quiz-note hidden" id="note${i}"></div></fieldset>`).join('')}
      <div class="actions"><button type="submit" class="btn primary">Проверить тест</button><button type="button" class="btn" data-retry>Начать заново</button></div>
      <div id="quizResult" role="status" class="feedback hidden"></div>
    </form>`;
}
function render(){nav();const screen=$('screen');if(current===-1){screen.innerHTML=home();return}if(current===-3){screen.innerHTML=quizPage();if(saved.scores[selectedLevel]!==null)showScore();return}if(current===-2){screen.innerHTML=`<div class="lesson-heading"><h1>Редактор кода</h1></div><section class="card">${workspace()}</section>`;bindEditor();return}
 const l=lessons[current],tabs=[['theory','Теория'],['practice','Практика'],['case','Кейс']];if(l.video)tabs.push(['video','Видео']);
 screen.innerHTML=`<div class="lesson-heading"><div class="eyebrow">Урок ${current+1} / 5 · ${esc(levels[lessonLevel(current)].name)}</div><h1>${esc(l.title)}</h1><p>${esc(l.desc)}</p></div><nav class="tabs" aria-label="Разделы урока">${tabs.map(([v,t])=>`<button data-tab="${v}" class="${tab===v?'active':''}">${t}${saved.done[current+'-'+v]?' ✓':''}</button>`).join('')}</nav>${tab==='theory'?theory(l):tab==='video'?video():exercise()}<div class="bottom"><button class="btn" data-lesson="${current-1}">${current===0?'← Главная':'← Назад'}</button>${current<4&&lessonLevel(current)===lessonLevel(current+1)?`<button class="btn" data-lesson="${current+1}">Следующий урок →</button>`:`<button class="btn primary" data-level="${lessonLevel(current)}">К тесту уровня →</button>`}</div>`;
 if(tab==='practice'||tab==='case')bindEditor();
 if(tab==='video')$('videoFile').addEventListener('change',e=>{const f=e.target.files[0];if(!f)return;releaseVideo();videoURL=URL.createObjectURL(f);const player=document.createElement('video');player.controls=true;player.src=videoURL;$('videoBox').replaceChildren(player)});
}
// 6. Редактор, проверка и тест.
function run(){const d=draft();const css=d.css.replace(/<\/style/gi,'<\\/style');const head='<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>'+css+'</style>';const h=d.html;$('preview').srcdoc=/<\/head\s*>/i.test(h)?h.replace(/<\/head\s*>/i,head+'</head>'):head+h}
function bindEditor(){const ed=$('editor');ed.addEventListener('input',()=>{draft()[lang]=ed.value;store();run()});ed.addEventListener('keydown',e=>{if(e.key==='Tab'){e.preventDefault();ed.setRangeText('  ',ed.selectionStart,ed.selectionEnd,'end');ed.dispatchEvent(new Event('input'))}});run()}
function check(){const d=draft(),doc=new DOMParser().parseFromString(d.html,'text/html');const results=task().checks.map(([label,fn])=>{try{return [label,!!fn(doc,d.css)]}catch{return [label,false]}});const ok=results.every(x=>x[1]);if(ok){saved.done[key()]=true;store();nav()}const f=$('feedback');f.className='feedback '+(ok?'ok':'bad');f.innerHTML=`<strong>${ok?'Задание выполнено!':'Проверь условия:'}</strong>${results.map(([label,pass])=>`<div>${pass?'✓':'✗'} ${esc(label)}</div>`).join('')}`}
// Подсчёт баллов и переход на следующий уровень.
function calculateScore() {
  const questions = levels[selectedLevel].questions;
  return questions.filter((q, i) => saved.answers[selectedLevel][i] === q.answer).length;
}
function showScore() {
  const questions = levels[selectedLevel].questions;
  const score = saved.scores[selectedLevel];
  questions.forEach((q, i) => {
    const correct = saved.answers[selectedLevel][i] === q.answer;
    $('q' + i).className = 'card quiz-item ' + (correct ? 'correct' : 'wrong');
    $('note' + i).className = 'quiz-note';
    $('note' + i).textContent = (correct ? 'Верно. ' : 'Ошибка. ') + q.explanation;
  });
  const result = $('quizResult');
  const passed = score >= passingScore;
  result.className = 'feedback ' + (passed ? 'ok' : 'bad');
  result.innerHTML = `<strong>Результат: ${score} из 4 (${score*25}%)</strong>`;
  if (!passed) {
    result.innerHTML += '<p>Повтори материал и попробуй снова. Нужно минимум 3 балла.</p>';
  } else if (selectedLevel < levels.length - 1) {
    const nextLevel = selectedLevel + 1;
    result.innerHTML += `<p>Уровень пройден. Открыт следующий: ${esc(levels[nextLevel].name)}.</p>
      <div class="actions"><button type="button" class="btn primary" data-next-level="${nextLevel}">Следующий уровень →</button></div>`;
  } else {
    result.innerHTML += '<p>Все три уровня пройдены!</p><div class="actions"><button type="button" class="btn primary" data-home>На главную</button></div>';
  }
}
// При изменении ответа убираем старую оценку, но не закрываем пройденные уровни.
document.addEventListener('change', event => {
  if (!event.target.matches('#quizForm input[type=radio]')) return;
  const i = Number(event.target.name.slice(1));
  saved.answers[selectedLevel][i] = Number(event.target.value);
  saved.scores[selectedLevel] = null;
  store();
  $('quizResult').className = 'feedback hidden';
  document.querySelectorAll('.quiz-note').forEach(note => note.className = 'quiz-note hidden');
  document.querySelectorAll('.quiz-item').forEach(item => item.className = 'card quiz-item');
});
// Успешный тест открывает следующий уровень и сохраняет прогресс.
document.addEventListener('submit', event => {
  if (event.target.id !== 'quizForm') return;
  event.preventDefault();
  const score = calculateScore();
  saved.scores[selectedLevel] = score;
  if (score >= passingScore) {
    saved.passed[selectedLevel] = true;
    saved.unlocked = Math.max(saved.unlocked, Math.min(selectedLevel + 1, levels.length - 1));
  }
  store();
  render();
  $('quizResult').scrollIntoView({block: 'nearest'});
});
// 7. Обработка кнопок. Атрибут data-* определяет действие кнопки.
document.addEventListener('click',async e=>{const b=e.target.closest('button');if(!b)return;const a=b.dataset;
 if(b.id==='menuButton'){const open=$('sidebar').classList.toggle('open');b.setAttribute('aria-expanded',open);return}
 if('home'in a)return go(-1);if('lab'in a)return go(-2);if('quiz'in a){selectedLevel=saved.unlocked;return go(-3)}
 if('level'in a){const i=Number(a.level);if(i<=saved.unlocked){selectedLevel=i;go(-3)}return}
 if('nextLevel'in a){const i=Number(a.nextLevel);if(i<=saved.unlocked){selectedLevel=i;go(levels[i].lessonIds[0])}return}
 if('lesson'in a)return go(Number(a.lesson));
 if('tab'in a){releaseVideo();tab=a.tab;lang=current>=2?'css':'html';render();return}
 if('lang'in a){lang=a.lang;render();$('editor').focus();return}
 if('example'in a){const l=lessons[current];saved.drafts.lab={html:l.html,css:l.css};store();go(-2);return}
 if('run'in a)return run();if('check'in a)return check();
 if('reset'in a){if(confirm('Сбросить код?')){delete saved.drafts[key()];store();render()}return}
 if('retry'in a){saved.answers[selectedLevel]={};saved.scores[selectedLevel]=null;store();render();window.scrollTo(0,0);return}
 if('copy'in a){try{await navigator.clipboard.writeText(lessons[current][a.copy]);b.textContent='Скопировано'}catch{b.textContent='Скопируй вручную'}return}
});
render();
</script>
</body>
</html>
