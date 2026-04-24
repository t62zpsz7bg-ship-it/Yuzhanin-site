<p class="exp-desc">Обширная коллекция вин из Европы, Грузии и Нового Света. Наш сомелье поможет с выбором.</p>
      </div>
      <div class="exp-card">
        <div class="exp-number">03</div>
        <div class="exp-icon">🎊</div>
        <h3 class="exp-title">Частные события</h3>
        <p class="exp-desc">Свадьбы, корпоративы, дни рождения. Закрытые залы на 20–200 человек. Индивидуальное меню.</p>
      </div>
    </div>
  </div>
</section>

<!-- RESERVE -->
<section class="reserve-section" id="reserve">
  <div class="reserve-inner reveal">
    <p class="section-label">— Бронирование</p>
    <h2 class="section-title">Забронируй<br><em>стол</em></h2>
    <p class="reserve-sub">Ваш вечер начинается здесь</p>
    <div class="reserve-form">
      <input class="form-field" type="text" placeholder="Ваше имя">
      <input class="form-field" type="tel" placeholder="Телефон">
      <input class="form-field" type="date" placeholder="Дата">
      <input class="form-field" type="number" placeholder="Количество гостей">
      <button class="form-submit">Подтвердить бронирование</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div>
      <div class="footer-brand">Юзханин</div>
      <p class="footer-desc">Ресторан высокой кухни<br>в сердце Ташкента</p>
    </div>
    <div class="footer-col">
      <h4>Навигация</h4>
      <ul>
        <li>О нас</li>
        <li>Меню</li>
        <li>Атмосфера</li>
        <li>Бронирование</li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Часы работы</h4>
      <ul>
        <li>Пн – Чт: 11:00 – 00:00</li>
        <li>Пт – Сб: 11:00 – 02:00</li>
        <li>Воскресенье: 11:00 – 00:00</li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Контакты</h4>
      <ul>
        <li>+998 90 026 36 36</li>
        <li>Turkiston ko'chasi 12a</li>
        <li>Instagram</li>
        <li>Telegram</li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2025 Юзханин. Все права защищены.</p>
    <p>Ташкент, Узбекистан</p>
  </div>
</footer>

<script>
  // Custom cursor
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;

  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    cursor.style.left = mx + 'px';
    cursor.style.top = my + 'px';
  });

  function animateRing() {
    rx += (mx - rx) * 0.12;
    ry += (my - ry) * 0.12;
    ring.style.left = rx + 'px';
    ring.style.top = ry + 'px';
    requestAnimationFrame(animateRing);
  }
  animateRing();

  document.querySelectorAll('a, button, .menu-tab').forEach(el => {
    el.addEventListener('mouseenter', () => {
      ring.style.transform = 'translate(-50%, -50%) scale(1.8)';
      ring.style.opacity = '0.3';
    });
    el.addEventListener('mouseleave', () => {
      ring.style.transform = 'translate(-50%, -50%) scale(1)';
      ring.style.opacity = '0.6';
    });
  });

  // Scroll reveal
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) e.target.classList.add('visible');
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  // Menu tabs
  document.querySelectorAll('.menu-tab').forEach(tab => {
    tab.addEventListener('click', () => {
      document.querySelectorAll('.menu-tab').forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
    });
  });
</script>
</body>
</html>