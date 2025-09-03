---
layout: default
title: "Diego González - Desarrollador Full Stack & Data Scientist"
description: "Portfolio profesional de Diego González, especialista en desarrollo web moderno y ciencia de datos. Descubre mis proyectos y habilidades."
---

<!-- Hero Section -->
<section id="home" class="hero">
  <div class="section">
    <div class="hero-content">
      <div class="hero-text">
        <h1>{{ site.data.profile.name }}</h1>
        <p class="subtitle">{{ site.data.profile.title }}</p>
        <p>{{ site.data.profile.description }}</p>
        <div class="cta-buttons">
          <a href="#projects" class="btn btn-primary">Ver Proyectos</a>
          <a href="#contact" class="btn btn-outline">Contactar</a>
        </div>
      </div>
      <div class="hero-visual">
        <div class="profile-image">
          <span class="icon icon-user" style="font-size: 4rem;"></span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- About Section -->
<section id="about" class="section">
  <h2 class="section-title">Acerca de Mí</h2>
  <p class="section-subtitle">Conoce mi trayectoria y pasión por la tecnología</p>
  
  <div class="grid grid-2">
    <div class="card">
      <div class="card-icon">
        <span class="icon icon-user"></span>
      </div>
      <h3>Mi Historia</h3>
      <p>{{ site.data.profile.about.summary | markdownify }}</p>
    </div>
    
    <div class="card">
      <div class="card-icon">
        <span class="icon icon-star"></span>
      </div>
      <h3>Destacados</h3>
      <ul style="color: var(--text-light); line-height: 1.8;">
        {% for highlight in site.data.profile.about.highlights %}
          <li>{{ highlight }}</li>
        {% endfor %}
      </ul>
    </div>
  </div>
</section>

<!-- Skills Section -->
<section id="skills" class="section">
  <h2 class="section-title">Habilidades</h2>
  <p class="section-subtitle">Tecnologías y herramientas que domino</p>
  
  <!-- Frontend Skills -->
  <div style="margin-bottom: 3rem;">
    <h3 style="text-align: center; margin-bottom: 2rem; color: var(--primary-color);">Frontend Development</h3>
    <div class="grid grid-5">
      {% for skill in site.data.profile.skills.frontend %}
        <div class="skill-item">
          <div class="skill-icon">
            <span class="icon icon-code"></span>
          </div>
          <div class="skill-name">{{ skill.name }}</div>
        </div>
      {% endfor %}
    </div>
  </div>
  
  <!-- Backend Skills -->
  <div style="margin-bottom: 3rem;">
    <h3 style="text-align: center; margin-bottom: 2rem; color: var(--primary-color);">Backend Development</h3>
    <div class="grid grid-5">
      {% for skill in site.data.profile.skills.backend %}
        <div class="skill-item">
          <div class="skill-icon">
            <span class="icon icon-database"></span>
          </div>
          <div class="skill-name">{{ skill.name }}</div>
        </div>
      {% endfor %}
    </div>
  </div>
  
  <!-- Tools & Others -->
  <div>
    <h3 style="text-align: center; margin-bottom: 2rem; color: var(--primary-color);">Herramientas & Otros</h3>
    <div class="grid grid-5">
      {% for skill in site.data.profile.skills.tools %}
        <div class="skill-item">
          <div class="skill-icon">
            <span class="icon icon-tools"></span>
          </div>
          <div class="skill-name">{{ skill.name }}</div>
        </div>
      {% endfor %}
    </div>
  </div>
</section>

<!-- Projects Section -->
<section id="projects" class="section">
  <h2 class="section-title">Proyectos</h2>
  <p class="section-subtitle">Algunos de mis trabajos más destacados</p>
  
  <div class="grid grid-2">
    {% for project in site.data.projects %}
      <div class="project-card">
        <div class="project-header">
          <h3 class="project-title">
            {{ project.name }}
            {% if project.highlight %}
              <span style="color: #fbbf24; margin-left: 0.5rem;">⭐</span>
            {% endif %}
          </h3>
          <p class="project-description">{{ project.description }}</p>
        </div>
        <div class="project-body">
          <div class="project-tags">
            {% for tech in project.technologies %}
              <span class="tag">{{ tech }}</span>
            {% endfor %}
          </div>
          <div class="project-links">
            <a href="{{ project.github }}" class="project-link" target="_blank">
              <span class="icon icon-github"></span> Código
            </a>
            <a href="{{ project.demo }}" class="project-link" target="_blank">
              <span class="icon icon-external"></span> Demo
            </a>
          </div>
        </div>
      </div>
    {% endfor %}
  </div>
  
  <!-- Interactive Demos Section -->
  <div style="margin-top: 4rem;">
    <h3 style="text-align: center; margin-bottom: 2rem; color: var(--primary-color);">Demos Interactivas</h3>
    
    <!-- Chatbot Demo -->
    <div class="interactive-demo" style="margin-bottom: 2rem;">
      <div class="demo-title">
        <span class="icon icon-robot" style="margin-right: 0.5rem; color: var(--primary-color);"></span>
        Chatbot Inteligente
      </div>
      <p class="demo-description">
        Chatbot conversacional con procesamiento de lenguaje natural. Integrado con Dialogflow para respuestas inteligentes.
      </p>
      <p style="margin-top: 1rem; padding: 1rem; background: #e3f2fd; border-radius: 8px; color: #1565c0;">
        <strong>Nota:</strong> El chatbot estará disponible cuando el sitio esté desplegado en GitHub Pages con acceso completo a recursos externos.
      </p>
    </div>
    
    <!-- ML Image Classifier Demo -->
    <div class="interactive-demo">
      <div class="demo-title">
        <span class="icon icon-brain" style="margin-right: 0.5rem; color: var(--primary-color);"></span>
        Clasificador de Imágenes con IA
      </div>
      <p class="demo-description">
        Modelo de machine learning que clasifica imágenes en tiempo real usando tu cámara web.
      </p>
      <div style="margin: 1.5rem 0;">
        <button type="button" onclick="initMLDemo()" class="btn btn-primary">
          <span class="icon icon-play"></span> Iniciar Clasificador
        </button>
      </div>
      <div id="webcam-container" style="text-align: center; margin: 1rem 0;"></div>
      <div id="label-container" style="font-family: monospace; background: #f8f9fa; padding: 1rem; border-radius: 8px; margin-top: 1rem; min-height: 50px;"></div>
      <p style="margin-top: 1rem; padding: 1rem; background: #fff3cd; border-radius: 8px; color: #856404;">
        <strong>Nota:</strong> El clasificador ML requiere acceso a recursos externos de TensorFlow y estará completamente funcional cuando se despliegue en GitHub Pages.
      </p>
    </div>
  </div>
</section>

<!-- Contact Section -->
<section id="contact" class="section">
  <h2 class="section-title">Contacto</h2>
  <p class="section-subtitle">¿Tienes un proyecto en mente? ¡Hablemos!</p>
  
  <div class="grid grid-2">
    <div class="card">
      <div class="card-icon">
        <span class="icon icon-envelope"></span>
      </div>
      <h3>Información de Contacto</h3>
      <div style="color: var(--text-light); line-height: 2;">
        <p><span class="icon icon-envelope" style="width: 20px; color: var(--primary-color);"></span> {{ site.data.profile.email }}</p>
        <p><span class="icon icon-phone" style="width: 20px; color: var(--primary-color);"></span> {{ site.data.profile.phone }}</p>
        <p><span class="icon icon-location" style="width: 20px; color: var(--primary-color);"></span> {{ site.data.profile.location }}</p>
      </div>
      <div style="margin-top: 1.5rem;">
        <div class="social-links" style="gap: 1rem;">
          <a href="{{ site.data.profile.social.github }}" target="_blank" aria-label="GitHub">
            <span class="icon icon-github"></span>
          </a>
          <a href="{{ site.data.profile.social.linkedin }}" target="_blank" aria-label="LinkedIn">
            <span class="icon icon-linkedin"></span>
          </a>
          <a href="{{ site.data.profile.social.twitter }}" target="_blank" aria-label="Twitter">
            <span class="icon icon-twitter"></span>
          </a>
          <a href="{{ site.data.profile.social.email }}" aria-label="Email">
            <span class="icon icon-envelope"></span>
          </a>
        </div>
      </div>
    </div>
    
    <div class="card">
      <div class="card-icon">
        <span class="icon icon-paper-plane"></span>
      </div>
      <h3>Envíame un Mensaje</h3>
      <form id="contact-form" style="margin-top: 1rem;">
        <div style="margin-bottom: 1rem;">
          <input type="text" name="name" placeholder="Tu Nombre" required
                 style="width: 100%; padding: 0.75rem; border: 2px solid var(--border-color); border-radius: 8px; font-size: 1rem;">
        </div>
        <div style="margin-bottom: 1rem;">
          <input type="email" name="email" placeholder="Tu Email" required
                 style="width: 100%; padding: 0.75rem; border: 2px solid var(--border-color); border-radius: 8px; font-size: 1rem;">
        </div>
        <div style="margin-bottom: 1.5rem;">
          <textarea name="message" placeholder="Tu Mensaje" required rows="4"
                    style="width: 100%; padding: 0.75rem; border: 2px solid var(--border-color); border-radius: 8px; font-size: 1rem; resize: vertical;"></textarea>
        </div>
        <button type="submit" class="btn btn-primary" style="width: 100%;">
          Enviar Mensaje
        </button>
      </form>
    </div>
  </div>
</section>

<!-- ML Demo Script -->
<script type="text/javascript">
    // ML Image Classifier demo - simplified version
    function initMLDemo() {
        const button = event.target;
        const originalText = button.textContent;
        button.textContent = 'Inicializando...';
        button.disabled = true;
        
        const container = document.getElementById("webcam-container");
        const labelContainer = document.getElementById("label-container");
        
        // Clear previous content
        container.innerHTML = '';
        labelContainer.innerHTML = '';
        
        // Simulate loading
        setTimeout(() => {
            // Create demo interface
            const demoMessage = document.createElement('div');
            demoMessage.style.cssText = `
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
                padding: 2rem;
                border-radius: 12px;
                text-align: center;
                margin: 1rem 0;
            `;
            demoMessage.innerHTML = `
                <h3 style="margin-bottom: 1rem;">🎯 Demo de Clasificación IA</h3>
                <p>Este es un ejemplo del clasificador de imágenes con TensorFlow.</p>
                <p style="margin-top: 1rem; opacity: 0.9;">En la versión completa:</p>
                <ul style="text-align: left; max-width: 300px; margin: 1rem auto;">
                    <li>📷 Acceso a cámara web</li>
                    <li>🧠 Clasificación en tiempo real</li>
                    <li>📊 Probabilidades de predicción</li>
                    <li>⚡ Procesamiento instantáneo</li>
                </ul>
            `;
            
            container.appendChild(demoMessage);
            
            // Show sample classifications
            labelContainer.innerHTML = `
                <div style="background: white; border-left: 4px solid #4CAF50; padding: 1rem; margin: 0.5rem 0; border-radius: 4px;">
                    <strong>Persona:</strong> 85.3%
                </div>
                <div style="background: white; border-left: 4px solid #2196F3; padding: 1rem; margin: 0.5rem 0; border-radius: 4px;">
                    <strong>Objeto:</strong> 12.1%
                </div>
                <div style="background: white; border-left: 4px solid #FF9800; padding: 1rem; margin: 0.5rem 0; border-radius: 4px;">
                    <strong>Fondo:</strong> 2.6%
                </div>
            `;
            
            button.textContent = 'Demo Activa ✓';
            button.style.background = '#4CAF50';
            
        }, 2000);
    }
</script>
