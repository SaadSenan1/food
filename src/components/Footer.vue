<template>
  <footer class="footer">

    <!-- Wave Divider -->
    <div class="wave">
      <svg viewBox="0 0 1440 120">
        <path fill="#b80000" fill-opacity="1"
          d="M0,64L80,69.3C160,75,320,85,480,80C640,75,800,53,960,53.3C1120,53,1280,75,1360,85.3L1440,96V0H0Z">
        </path>
      </svg>
    </div>

    <div class="container footer-grid">

      <!-- Brand -->
      <div class="footer-col brand">
        <h2>🍔 مطعم النخبة</h2>
        <p>
          تجربة طعام استثنائية، جودة عالية، وتوصيل سريع إلى باب منزلك.
        </p>

        <div class="social-icons">
          <a href="#" aria-label="facebook">
            <svg viewBox="0 0 24 24"><path d="M22 12A10 10 0 1 0 12 22v-7h-2v-3h2V9.5A3 3 0 0 1 15 6h3v3h-2a1 1 0 0 0-1 1V12h3l-1 3h-2v7A10 10 0 0 0 22 12z"/></svg>
          </a>
          <a href="#" aria-label="instagram">
            <svg viewBox="0 0 24 24"><path d="M12 2c2.7 0 3 .01 4 .06a6 6 0 0 1 4.24 1.7A6 6 0 0 1 22 8c.05 1 .06 1.3.06 4s-.01 3-.06 4a6 6 0 0 1-1.7 4.24A6 6 0 0 1 16 22c-1 .05-1.3.06-4 .06s-3-.01-4-.06a6 6 0 0 1-4.24-1.7A6 6 0 0 1 2 16c-.05-1-.06-1.3-.06-4s.01-3 .06-4A6 6 0 0 1 3.76 3.76 6 6 0 0 1 8 2.06C9 2.01 9.3 2 12 2zm0 5a5 5 0 1 0 0 10 5 5 0 0 0 0-10zm6.5-1.5a1.2 1.2 0 1 1-2.4 0 1.2 1.2 0 0 1 2.4 0z"/></svg>
          </a>
        </div>
      </div>

      <!-- Links -->
      <div class="footer-col">
        <h4>روابط سريعة</h4>
        <ul>
          <li><a href="#">الرئيسية</a></li>
          <li><a href="#">القائمة</a></li>
          <li><a href="#">العروض</a></li>
          <li><a href="#">تواصل معنا</a></li>
        </ul>
      </div>

      <!-- Contact -->
      <div class="footer-col">
        <h4>معلومات التواصل</h4>
        <p>📍 دمشق - سوريا</p>
        <p>📞 0999 000 000</p>
        <p>✉ info@restaurant.com</p>
      </div>

      <!-- Newsletter -->
      <div class="newsletter">
  <div class="newsletter-box">
    <input type="email" placeholder="أدخل بريدك الإلكتروني" />
    <button class="subscribe-btn">اشتراك</button>
  </div>
</div>

    </div>

    <div class="footer-bottom">
      © 2026 جميع الحقوق محفوظة - مطعم النخبة
    </div>

  </footer>
</template>

<style scoped>
.footer {
  background: linear-gradient(180deg, #b80000, #7a0000);
  color: white;
  margin-top: 100px;
}

.wave svg {
  display: block;
  width: 100%;
  height: 80px;
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 40px;
  padding: 60px 30px;
}

.footer-col h2,
.footer-col h4 {
  margin-bottom: 15px;
}

.footer-col p {
  opacity: 0.85;
  line-height: 1.6;
}

ul {
  list-style: none;
  padding: 0;
}

ul li {
  margin-bottom: 8px;
}

ul a {
  color: white;
  text-decoration: none;
  transition: 0.3s;
}

ul a:hover {
  opacity: 0.7;
  padding-right: 6px;
}

.brand p {
  max-width: 250px;
}

.social-icons {
  display: flex;
  gap: 12px;
  margin-top: 15px;
}

.social-icons a {
  width: 36px;
  height: 36px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: 0.3s;
}

.social-icons a svg {
  width: 18px;
  fill: #b80000;
}

.social-icons a:hover {
  transform: translateY(-4px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

.newsletter {
  margin-top: 15px;
}

.newsletter-box {
  display: flex;
  align-items: center;
  background: white;
  border-radius: 50px;
  padding: 5px;
  overflow: hidden;
  box-shadow: 0 8px 20px rgba(0,0,0,0.15);
  transition: 0.3s ease;
}

.newsletter-box:focus-within {
  box-shadow: 0 8px 25px rgba(255,255,255,0.4);
  transform: translateY(-2px);
}

.newsletter input {
  flex: 1;
  border: none;
  outline: none;
  padding: 12px 15px;
  font-size: 14px;
  border-radius: 50px;
}

.subscribe-btn {
  background: linear-gradient(135deg, #ff2a2a, #b80000);
  color: white;
  border: none;
  padding: 10px 22px;
  border-radius: 50px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s ease;
}

.subscribe-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 6px 15px rgba(0,0,0,0.25);
}

.footer-bottom {
  text-align: center;
  padding: 15px;
  background: #550000;
  font-size: 14px;
}
</style>