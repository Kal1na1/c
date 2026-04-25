<!DOCTYPE html>
<html>
<head>
<style>
  body {
    background: linear-gradient(135deg, #0f172a, #1e293b);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Fira Mono', 'Courier New', monospace;
    margin: 0;
    padding: 20px;
  }
  .typewriter-container {
    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(4px);
    border-radius: 2rem;
    padding: 2rem 3rem;
    box-shadow: 0 25px 40px rgba(0,0,0,0.3), inset 0 1px 1px rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.2);
  }
  .typewriter {
    overflow: hidden;
    white-space: nowrap;
    display: inline-block;
    font-size: 1.8rem;
    font-weight: 500;
    color: #f0f9ff;
    text-shadow: 0 0 5px rgba(0,255,255,0.3);
    border-right: 3px solid #38bdf8;
    animation: 
      typing 4s ease-in-out infinite alternate,
      blink-caret 0.7s step-end infinite;
  }
  /* Комбинируем печать и стирание через keyframes */
  @keyframes typing {
    0% { width: 0; }
    25% { width: 100%; }      /* полностью напечатали */
    50% { width: 100%; }      /* пауза */
    75% { width: 0; }         /* стёрли */
    100% { width: 0; }        /* пауза перед повтором */
  }
  @keyframes blink-caret {
    0%, 100% { border-color: transparent; }
    50% { border-color: #38bdf8; }
  }
  /* Адаптация под мобильные экраны */
  @media (max-width: 720px) {
    .typewriter { font-size: 1.2rem; }
    .typewriter-container { padding: 1.2rem 1.8rem; }
  }
  /* лёгкая подпись под анимацией */
  .repo-note {
    text-align: center;
    margin-top: 1.5rem;
    font-size: 0.85rem;
    color: #94a3b8;
    letter-spacing: 1px;
  }
  .repo-note a {
    color: #7dd3fc;
    text-decoration: none;
    border-bottom: 1px dashed;
  }
</style>
</head>
<body>
<div>
  <div class="typewriter-container">
    <div class="typewriter">Hello, my test site will be hosted in this repository.</div>
  </div>
  <div class="repo-note">
    ✦ бесконечный цикл «печать → стирание» ✦
  </div>
</div>
</body>
</html>
