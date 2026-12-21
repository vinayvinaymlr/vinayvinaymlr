# Hi, I'm Vinay R Poojary 👋

### Creative Technologist | Graphic & UI/UX Designer

I'm passionate about combining creativity, design and technology to build meaningful digital experiences.

- 🎨 Graphic Design & Branding
- 🖥️ UI/UX Design
- 🎬 Video Editing & Motion Graphics
- 🤖 Exploring Artificial Intelligence
- 🌱 Learning GitHub and Open Source

## Creative Tools & Technologies

<p align="left">
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855135/Photoshop.svg" width="55" alt="Photoshop" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855135/Illustrator.svg" width="55" alt="Illustrator" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855135/Figma.svg" width="55" alt="Figma" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855173/Premiere_Pro.svg" width="55" alt="Premiere Pro" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855134/After_Effects.svg" width="55" alt="After Effects" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855135/Lightroom.svg" width="55" alt="Lightroom" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855135/Xd.svg" width="55" alt="Adobe XD" />
  <img src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797855135/InDesign.svg" width="55" alt="InDesign" />
</p>

### Connect with Me
<p align="center">
  <a href="https://www.instagram.com/vinay.offscript/" target="_blank">
    <img
      src="https://res.cloudinary.com/r9g7mmmq/image/upload/v1797856041/Connect_on_Instagram.png"
      alt="Let's Connect on Instagram"
      width="100%"
    />
  </a>
</p>

<div class="connect-buttons">

  <!-- Portfolio Button -->
  <a href="https://vinayrpoojary.myportfolio.com"
     class="button-3d portfolio"
     target="_blank"
     rel="noopener noreferrer">
    <span class="button-icon">↗</span>
    <span class="button-text">
      <small>EXPLORE MY</small>
      <strong>PORTFOLIO</strong>
    </span>
  </a>

  <!-- LinkedIn Button -->
  <a href="https://www.linkedin.com/in/vinay-r-poojary-61152a365/"
     class="button-3d linkedin"
     target="_blank"
     rel="noopener noreferrer">
    <span class="button-icon">in</span>
    <span class="button-text">
      <small>LET'S CONNECT ON</small>
      <strong>LINKEDIN</strong>
    </span>
  </a>

</div>

<style>
.connect-buttons {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 28px;
  padding: 20px 10px 30px;
}

.button-3d {
  position: relative;
  isolation: isolate;
  display: flex;
  align-items: center;
  gap: 15px;
  width: 245px;
  min-height: 76px;
  padding: 12px 20px;
  box-sizing: border-box;
  border-radius: 10px;
  color: white;
  text-decoration: none;
  font-family: Arial, sans-serif;
  transform: perspective(600px) rotateX(16deg);
  transition: transform 0.15s ease-in-out;
}

.button-3d::before {
  content: "";
  position: absolute;
  z-index: -1;
  inset: 0 0 8px;
  border-radius: 10px;
  box-shadow: inset 0 2px 5px rgba(255,255,255,.3);
}

.button-3d::after {
  content: "";
  position: absolute;
  z-index: -2;
  left: 2px;
  right: 2px;
  bottom: 0;
  height: 17px;
  border-radius: 0 0 9px 9px;
  transition: height .15s ease-in-out;
}

.portfolio::before {
  background: linear-gradient(135deg, #bd22a7, #f25d30);
}

.portfolio::after {
  background: linear-gradient(to bottom, #a51b78, #761b47);
}

.linkedin::before {
  background: linear-gradient(135deg, #2196f3, #0756b7);
}

.linkedin::after {
  background: linear-gradient(to bottom, #064b91, #073469);
}

.button-icon {
  display: grid;
  place-items: center;
  width: 43px;
  height: 43px;
  flex-shrink: 0;
  border-radius: 8px;
  background: rgba(255,255,255,.18);
  color: white;
  font-size: 25px;
  font-weight: bold;
}

.button-text {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.button-text small {
  font-size: 10px;
  letter-spacing: 1.5px;
  font-weight: bold;
}

.button-text strong {
  font-size: 18px;
  letter-spacing: 1px;
}

.button-3d:hover {
  transform: perspective(600px) rotateX(16deg) translateY(-3px);
}

.button-3d:hover::after {
  height: 20px;
}

.button-3d:active {
  transform: perspective(600px) rotateX(16deg) translateY(2px);
}

.button-3d:focus-visible {
  outline: 3px solid white;
  outline-offset: 5px;
}

@media (max-width: 550px) {
  .connect-buttons {
    flex-direction: column;
  }
}
</style>

---

*Creating, learning and building something new every day.*
