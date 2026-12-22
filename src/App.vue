<template>
  <div class="site-shell">
    <header class="site-header" :class="{ scrolled: isScrolled }">
      <a href="#top" class="brand" aria-label="Rachamalli Renusarika, back to top"><span class="brand-symbol">R<span class="brand-dot">.</span></span><span class="brand-name">RENUSARIKA</span></a>
      <nav class="desktop-nav" aria-label="Primary navigation">
        <a href="#about">About</a><a href="#projects">Projects</a><a href="#experience">Experience</a><a href="#certificates">Certificates</a>
      </nav>
      <a class="nav-contact" href="mailto:renusarikarachamalli@gmail.com">Let's connect <span aria-hidden="true">↗</span></a>
      <button class="menu-trigger" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen"><span></span><span></span></button>
      <nav v-if="menuOpen" class="mobile-nav" aria-label="Mobile navigation" @click="menuOpen=false"><a href="#about">About</a><a href="#projects">Projects</a><a href="#experience">Experience</a><a href="#certificates">Certificates</a><a href="#contact">Contact</a></nav>
    </header>

    <main>
      <section id="top" class="hero section-block">
        <div class="hero-background" aria-hidden="true"><div class="hero-glow hero-glow-a"></div><div class="hero-glow hero-glow-b"></div><div class="grid-lines"></div></div>
        <div class="hero-layout page-width">
          <div class="hero-copy">
            <div class="status-pill"><span class="status-light"></span> Computer Science · Class of 2027</div>
            <p class="hero-eyebrow">AI / MACHINE LEARNING / SOFTWARE ENGINEERING</p>
            <h1>Rachamalli<br/><em>Renu</em>sarika<span class="hero-period">.</span></h1>
            <p class="hero-description">I build intelligent systems with curiosity, care, and a love for solving difficult problems.</p>
            <div class="hero-actions"><a href="#projects" class="btn btn-primary">View my work <span>↗</span></a><a class="btn btn-outline" href="/assets/Rachamalli_Renusarika_Resume.pdf" download>Download résumé <span>↓</span></a></div>
            <div class="hero-facts"><div><strong>02</strong><span>Featured projects</span></div><div><strong>8.88</strong><span>Current CGPA</span></div><div><strong>2027</strong><span>Expected graduation</span></div></div>
          </div>
          <div class="hero-visual">
            <div class="hero-orbit" aria-hidden="true"><ThreeArtifact kind="hero" description="" /></div>
            <div class="hero-picture-wrap"><img src="/assets/portrait-1.webp" alt="Rachamalli Renusarika smiling, wearing a vibrant pink and ivory traditional outfit" class="hero-picture" fetchpriority="high" /></div>
            <div class="floating-fact one"><span class="floating-icon">✦</span><span>Machine learning<br/><strong>+ creative thinking</strong></span></div>
            <div class="floating-fact two"><span class="circle-illustration">◎</span><span>Learning by building.</span></div>
            <div class="hero-sparkle sparkle-a" aria-hidden="true">✳</div><div class="hero-sparkle sparkle-b" aria-hidden="true">✦</div>
          </div>
        </div>
        <div class="hero-bottom-stripe" aria-hidden="true"><span>PYTHON</span><i>◆</i><span>PYTORCH</span><i>◆</i><span>REINFORCEMENT LEARNING</span><i>◆</i><span>GPU COMPUTING</span><i>◆</i><span>PROBLEM SOLVING</span><i>◆</i><span>PYTHON</span><i>◆</i></div>
      </section>

      <section id="about" class="about section-block">
        <div class="page-width about-layout">
          <div class="about-photo-col reveal"><div class="about-photo-frame"><img src="/assets/portrait-2.webp" alt="Renusarika standing outdoors in a green and maroon traditional outfit" loading="lazy" /><div class="about-photo-badge">Hi, I'm Renu <span>✳</span></div></div><div class="about-star" aria-hidden="true">✴</div></div>
          <div class="about-copy reveal"><span class="section-label"><span class="label-line"></span> ABOUT ME</span><h2>A curious mind.<br/><span class="serif-italic">A builder</span> at heart.</h2><p>I'm a Computer Science and Engineering student at Annamacharya Institute of Technology and Sciences, Tirupati, specializing in IoT, Cyber Security and Blockchain Technology.</p><p>My interests lie in machine learning, reinforcement learning and the systems that make models train more efficiently. I enjoy taking an idea from experimentation to something that can be explained, measured and improved.</p><div class="about-cards"><div><span class="about-card-icon">⌘</span><span>Python, Java & C</span></div><div><span class="about-card-icon">◈</span><span>AI & Machine Learning</span></div><div><span class="about-card-icon">✳</span><span>Curiosity-led engineering</span></div></div><div class="about-edu"><strong>B.Tech · Computer Science (CIC)</strong><span>2023–2027 (expected) · CGPA 8.88/10</span></div></div>
        </div>
      </section>

      <section id="projects" class="projects section-block">
        <div class="page-width">
          <div class="section-heading reveal"><div><span class="section-label"><span class="label-line"></span> SELECTED PROJECTS</span><h2>Things I've <span class="serif-italic violet">built.</span></h2></div><p>Two technical projects exploring how intelligent systems make decisions and how deep learning can be trained more efficiently.</p></div>
          <article class="project-card project-gpu reveal" :class="{ 'card-expanded': gpuExploded }">
            <div class="project-details"><div class="project-top"><span class="project-number">01 / DEEP LEARNING</span><span class="project-bloom">✳</span></div><h3>GPU-Optimized<br/>Training Pipeline</h3><p>A PyTorch training workflow designed around data preparation, mini-batch processing, model checkpointing and performance monitoring.</p><div class="project-list"><span>GPU memory analysis</span><span>Training speed</span><span>Checkpointing</span></div><div class="project-actions"><button class="btn btn-light" @click="gpuExploded=!gpuExploded">{{ gpuExploded ? 'Reassemble model' : 'Explore 3D layers' }} <span>{{ gpuExploded ? '↙' : '↗' }}</span></button><span class="interaction-note">{{gpuExploded ? 'Expanded hardware-inspired visualization' : 'Interactive 3D model'}}</span></div></div>
            <div class="project-scene"><div class="gpu-aura" aria-hidden="true"></div><ThreeArtifact kind="gpu" :exploded="gpuExploded" description="A colorful hardware-inspired 3D exploded view symbolizing the GPU-optimized deep learning training pipeline" /><div class="scene-label">PYTORCH <span>·</span> CUDA <span>·</span> NUMPY</div></div>
          </article>
          <article class="project-card project-rl reveal">
            <div class="project-details"><div class="project-top"><span class="project-number">02 / REINFORCEMENT LEARNING</span><span class="project-bloom">◎</span></div><h3>Intelligent Task<br/>Scheduling</h3><p>Designed a reinforcement learning environment using Proximal Policy Optimization (PPO) to schedule work based on priorities, workload and resource availability.</p><div class="project-list"><span>PPO agent</span><span>Resource utilization</span><span>Throughput</span></div><div class="project-actions"><button class="btn btn-light" @click="runTasks">{{simRunning ? 'Simulation running…' : 'Try a scheduling demo'}} <span>↗</span></button><span class="interaction-note">Illustrative animation, not actual model output</span></div></div>
            <div class="project-scene rl-scene"><ThreeArtifact kind="rl" description="A three dimensional illustration of three task scheduling lanes with moving work units" /><div class="demo-queue"><div class="demo-queue-heading"><span class="live-dot"></span> TASK ALLOCATION</div><div v-for="(task,i) in demoTasks" :key="i" class="demo-task"><span>{{task.name}}</span><div class="demo-track"><div class="demo-progress" :style="{width:task.percent+'%', background:task.color}"></div></div><small>{{task.percent}}%</small></div></div></div>
          </article>
        </div>
      </section>

      <section class="skills section-block"><div class="page-width"><div class="section-heading reveal"><div><span class="section-label"><span class="label-line"></span> TOOLKIT</span><h2>What I <span class="serif-italic coral">work with.</span></h2></div><p>A focused foundation in programming, machine learning, software development and the tools I use to experiment and build.</p></div><div class="skills-grid reveal"><div v-for="(group,i) in skillGroups" :key="group.title" class="skill-tile"><span class="skill-tile-icon">{{group.icon}}</span><span class="skill-tile-index">0{{i+1}}</span><h3>{{group.title}}</h3><div class="skill-pills"><span v-for="skill in group.items" :key="skill">{{skill}}</span></div></div></div></div></section>

      <section id="experience" class="experience section-block"><div class="page-width"><div class="section-heading reveal"><div><span class="section-label"><span class="label-line"></span> EXPERIENCE</span><h2>Learning in <span class="serif-italic peach">practice.</span></h2></div><p>Learning beyond the classroom through practical workflows, experimentation and industry-oriented training.</p></div><div class="experience-layout"><div class="experience-card reveal"><span class="exp-accent">✺</span><div class="exp-kicker">MAY — NOVEMBER 2026</div><h3>AI & Machine<br/>Learning Intern</h3><h4>CHV Apps</h4><p>Worked with Python-based data preparation, machine learning experiments, model testing and evaluation using NumPy, pandas and Jupyter Notebook.</p><div class="exp-tag">6-month internship</div></div><div class="experience-card exp-card-two reveal"><span class="exp-accent">✳</span><div class="exp-kicker">DECEMBER 2025 — MAY 2026</div><h3>Salesforce Developer<br/>Virtual Internship</h3><h4>SmartInternz / AICTE program</h4><p>Completed a 26-week virtual internship covering Salesforce fundamentals, process automation, Apex, testing, debugging and Lightning Web Components.</p><div class="exp-tag">26-week virtual internship</div></div></div></div></section>

      <section id="certificates" class="certificates section-block"><div class="page-width"><div class="section-heading reveal"><div><span class="section-label"><span class="label-line"></span> CERTIFICATIONS</span><h2>A record of <span class="serif-italic lime">learning.</span></h2></div><p>Original completion certificates, displayed as images. Select a certificate to see it clearly.</p></div><div class="cert-grid"><button class="cert-card reveal" @click="openCertificate(0)" aria-label="View CHV Apps AI and Machine Learning internship completion certificate"><div class="cert-image"><img src="/assets/certificate-chv-apps.webp" alt="CHV Apps AI and Machine Learning Internship Completion Certificate issued November 2026" loading="lazy" /></div><span class="cert-meta"><span><strong>AI & Machine Learning Internship</strong><small>CHV Apps · November 2026</small></span><span class="cert-open" aria-hidden="true">↗</span></span></button><button class="cert-card reveal" @click="openCertificate(1)" aria-label="View Salesforce Developer Virtual Internship certificate"><div class="cert-image"><img src="/assets/certificate-salesforce.webp" alt="Salesforce Developer Virtual Internship certificate issued May 2026" loading="lazy" /></div><span class="cert-meta"><span><strong>Salesforce Developer Virtual Internship</strong><small>SmartInternz / AICTE · May 2026</small></span><span class="cert-open" aria-hidden="true">↗</span></span></button></div></div></section>

      <section id="contact" class="contact section-block"><div class="page-width contact-wrap reveal"><div class="contact-decoration" aria-hidden="true">✳</div><span class="section-label light-label">LET'S CONNECT</span><h2>Have an interesting<br/><span class="serif-italic">problem to solve?</span></h2><p>I'm always interested in thoughtful engineering, meaningful problems, and opportunities to learn.</p><div class="contact-actions"><a class="btn btn-contact" href="mailto:renusarikarachamalli@gmail.com">Send an email <span>↗</span></a><button class="btn btn-copy" @click="copyEmail">{{copied ? 'Email copied!' : 'Copy email address'}} <span>{{copied ? '✓' : '⧉'}}</span></button></div><div class="contact-email">renusarikarachamalli@gmail.com</div></div></section>
    </main>
    <footer class="footer"><div class="page-width footer-inner"><span class="footer-brand">R<span>.</span> <small>RACHAMALLI RENUSARIKA</small></span><span>Designed to reflect the work behind the résumé.</span><a href="#top">Back to top ↑</a></div></footer>

    <div v-if="selectedCertificate !== null" class="lightbox" role="dialog" aria-modal="true" :aria-label="certificateData[selectedCertificate].title" @click.self="selectedCertificate=null" @keydown.esc="selectedCertificate=null"><button class="lightbox-close" aria-label="Close certificate" @click="selectedCertificate=null">×</button><div class="lightbox-content"><img :src="certificateData[selectedCertificate].src" :alt="certificateData[selectedCertificate].title" /><p>{{certificateData[selectedCertificate].title}}</p></div></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import ThreeArtifact from './components/ThreeArtifact.vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import Lenis from 'lenis'

gsap.registerPlugin(ScrollTrigger)
const isScrolled = ref(false)
const menuOpen = ref(false)
const gpuExploded = ref(false)
const simRunning = ref(false)
const copied = ref(false)
const selectedCertificate = ref(null)
const email = 'renusarikarachamalli@gmail.com'
const demoTasks = ref([{name:'High-priority',percent:75,color:'#f48ba8'},{name:'Compute tasks',percent:54,color:'#9b8dff'},{name:'Background',percent:31,color:'#71dfc8'}])
const certificateData = [
 {src:'/assets/certificate-chv-apps.webp',title:'AI & Machine Learning Internship — CHV Apps'},
 {src:'/assets/certificate-salesforce.webp',title:'Salesforce Developer Virtual Internship — SmartInternz / AICTE'}
]
const skillGroups = [
 {title:'Programming',icon:'{ }',items:['Python','Java','C','JavaScript','SQL']},
 {title:'AI & ML',icon:'✳',items:['PyTorch','scikit-learn','Reinforcement Learning','NumPy','pandas']},
 {title:'ML Systems',icon:'◈',items:['GPU Profiling','Mini-batch Training','Model Evaluation','Checkpointing']},
 {title:'Development',icon:'⌘',items:['REST APIs','Git / GitHub','MySQL','Jupyter','Postman','Salesforce']}
]
let lenis, onScroll, simTimer, copyTimer, escHandler
const prefersReduced = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches
function runTasks() {
 if (simRunning.value) return
 simRunning.value=true
 const start=performance.now()
 const initial=[75,54,31]
 const tick=()=> {
  const progress=Math.min((performance.now()-start)/2100,1)
  demoTasks.value=demoTasks.value.map((t,i)=>({...t, percent:Math.round(initial[i]+(98-initial[i])*progress)}))
  if (progress < 1) simTimer=requestAnimationFrame(tick)
  else {simRunning.value=false; setTimeout(()=>{ demoTasks.value=demoTasks.value.map((t,i)=>({...t,percent:initial[i]})) },1000)}
 }
 simTimer=requestAnimationFrame(tick)
}
async function copyEmail(){
 try {await navigator.clipboard.writeText(email);copied.value=true;clearTimeout(copyTimer);copyTimer=setTimeout(()=>{copied.value=false},1800)}
 catch {location.href=`mailto:${email}`}
}
function openCertificate(index){ selectedCertificate.value=index; nextTick(()=>document.querySelector('.lightbox-close')?.focus()) }
onMounted(()=>{
 onScroll=()=>{isScrolled.value=window.scrollY>30}
 window.addEventListener('scroll',onScroll,{passive:true})
 escHandler=e=>{if(e.key==='Escape'){selectedCertificate.value=null;menuOpen.value=false}}
 window.addEventListener('keydown',escHandler)
 if (!prefersReduced()) {
  lenis=new Lenis({duration:1.2, easing:t=>Math.min(1,1.001-Math.pow(2,-10*t)),smoothWheel:true})
  lenis.on('scroll',ScrollTrigger.update)
  gsap.ticker.add(tickLenis)
  gsap.ticker.lagSmoothing(0)
  gsap.from('.hero-copy > *',{y:24,opacity:0,duration:.85,stagger:.1,ease:'power3.out',delay:.1})
  gsap.from('.hero-picture-wrap',{y:45,opacity:0,rotate:3,duration:1.1,ease:'power3.out',delay:.2})
  gsap.utils.toArray('.reveal').forEach(el=>{
   gsap.from(el,{y:47,opacity:0,duration:.9,ease:'power2.out',scrollTrigger:{trigger:el,start:'top 90%',once:true}})
  })
 }
})
function tickLenis(t){lenis?.raf(t*1000)}
onBeforeUnmount(()=>{
 window.removeEventListener('scroll',onScroll)
 window.removeEventListener('keydown',escHandler)
 cancelAnimationFrame(simTimer);clearTimeout(copyTimer)
 gsap.ticker.remove(tickLenis);ScrollTrigger.getAll().forEach(t=>t.kill());lenis?.destroy()
})
</script>
