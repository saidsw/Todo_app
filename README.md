# Todo_app
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="theme-color" content="#0ea5a4" />
  <link rel="manifest" href="manifest.json">
  <link rel="icon" href="icons/icon-192.png">
  <title>المهام — PWA</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>المهام</h1>
    <button id="addBtn" title="إضافة مهمة">+</button>
  </header>

  <main>
    <div class="controls">
      <input id="search" placeholder="ابحث عن مهمة..." />
      <select id="filter">
        <option value="all">الكل</option>
        <option value="active">غير منجزة</option>
        <option value="done">منجزة</option>
      </select>
      <select id="sort">
        <option value="newest">الأحدث أولاً</option>
        <option value="oldest">الأقدم أولاً</option>
        <option value="priority">الأولوية</option>
        <option value="duedate">تاريخ الاستحقاق</option>
      </select>
    </div>

    <ul id="tasksList" class="tasks"></ul>

    <div id="empty" class="empty">ما عندك مهام — اضغط + لإضافة</div>
  </main>

  <div id="modal" class="modal hidden" aria-hidden="true">
    <form id="taskForm" class="modal-content">
      <h2 id="modalTitle">إضافة مهمة</h2>
      <label>العنوان <input type="text" id="title" required></label>
      <label>التفاصيل <textarea id="details"></textarea></label>
      <label>الأولوية
        <select id="priority">
          <option value="high">عالية</option>
          <option value="medium" selected>متوسطة</option>
          <option value="low">منخفضة</option>
        </select>
      </label>
      <label><input type="checkbox" id="dueToggle"> تحديد موعد الاستحقاق</label>
      <label id="dueLabel" class="hidden">تاريخ ووقت <input type="datetime-local" id="dueDate"></label>
      <div class="actions">
        <button type="button" id="cancel">إلغاء</button>
        <button type="submit" id="save">حفظ</button>
      </div>
    </form>
  </div>

  <script src="app.js"></script>
</body>
</html>
