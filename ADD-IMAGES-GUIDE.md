# Adding Images and Videos to Your Portfolio

## 📁 File Organization

First, create this folder structure in the same directory as your HTML file:

```
your-portfolio/
├── index.html (your portfolio file)
├── images/
│   ├── hero/
│   ├── projects/
│   ├── samples/
│   └── about/
└── videos/
    └── projects/
```

---

## 🖼️ 1. HERO SECTION

### Replace the decorative circle with an image:

**Original code (around line 400):**
```html
<div class="hero-visual">
    <div class="hero-circle">
        <div class="hero-monogram">L</div>
    </div>
</div>
```

**Replace with:**
```html
<div class="hero-visual">
    <div class="hero-circle">
        <img src="images/hero/profile.jpg" alt="Lina Sangeun Lee" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
    </div>
</div>
```

**Or add as background:**
```html
<div class="hero-visual">
    <div class="hero-circle" style="background-image: url('images/hero/profile.jpg'); background-size: cover; background-position: center;">
        <!-- Remove the monogram or overlay it on the image -->
    </div>
</div>
```

---

## 🎨 2. PROJECT VISUALS

### Option A: Replace with Project Screenshots

**Original code (around line 500):**
```html
<div class="project-visual">
    <div class="project-text-wrapper">Grace<br>Brinkly</div>
</div>
```

**Replace with image:**
```html
<div class="project-visual">
    <img src="images/projects/persona-research.jpg" alt="Persona Research Project" style="width: 100%; height: 100%; object-fit: cover;">
</div>
```

**Or keep overlay effect with image background:**
```html
<div class="project-visual" style="background-image: url('images/projects/persona-research.jpg'); background-size: cover; background-position: center;">
    <div class="project-text-wrapper" style="background: rgba(30, 58, 71, 0.7); padding: 2rem;">
        Grace<br>Brinkly
    </div>
</div>
```

### Option B: Add Video Background

```html
<div class="project-visual" style="position: relative; overflow: hidden;">
    <video autoplay loop muted playsinline style="width: 100%; height: 100%; object-fit: cover;">
        <source src="videos/projects/persona-demo.mp4" type="video/mp4">
        <source src="videos/projects/persona-demo.webm" type="video/webm">
    </video>
    <div class="project-text-wrapper" style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); z-index: 10;">
        Grace<br>Brinkly
    </div>
</div>
```

---

## 🎭 3. DESIGN SAMPLES

**Original code (around line 600):**
```html
<div class="sample">
    <div class="sample-visual">
        <div class="sample-text">Grace Brinkly</div>
    </div>
    <h4 class="sample-title">Vintage Typography</h4>
    <p class="sample-caption">Mid-century script exploration</p>
</div>
```

**Replace with actual design images:**
```html
<div class="sample">
    <div class="sample-visual" style="background: none; padding: 0;">
        <img src="images/samples/grace-brinkly.jpg" alt="Grace Brinkly Typography" style="width: 100%; height: 100%; object-fit: cover;">
    </div>
    <h4 class="sample-title">Vintage Typography</h4>
    <p class="sample-caption">Mid-century script exploration</p>
</div>
```

**Use your uploaded images:**
```html
<!-- Sample 1 - Grace Brinkly -->
<div class="sample">
    <div class="sample-visual" style="background: none; padding: 0;">
        <img src="images/samples/IMG_1149.PNG" alt="Grace Brinkly" style="width: 100%; height: 100%; object-fit: cover;">
    </div>
    <h4 class="sample-title">Vintage Typography</h4>
    <p class="sample-caption">Mid-century script exploration</p>
</div>

<!-- Sample 2 - Letterforms -->
<div class="sample">
    <div class="sample-visual" style="background: none; padding: 0;">
        <img src="images/samples/IMG_1148.PNG" alt="Letterform Study" style="width: 100%; height: 100%; object-fit: cover;">
    </div>
    <h4 class="sample-title">Letterform Study</h4>
    <p class="sample-caption">Geometric construction</p>
</div>

<!-- Sample 3 - Let's eat cake -->
<div class="sample">
    <div class="sample-visual" style="background: none; padding: 0;">
        <img src="images/samples/IMG_1147.PNG" alt="Event Design" style="width: 100%; height: 100%; object-fit: cover;">
    </div>
    <h4 class="sample-title">Event Design</h4>
    <p class="sample-caption">Playful celebrations</p>
</div>

<!-- Continue for other samples -->
```

---

## 👤 4. ABOUT SECTION

**Original code (around line 700):**
```html
<div class="about-visual">
    <div class="about-monogram">LSL</div>
</div>
```

**Replace with photo:**
```html
<div class="about-visual" style="background: none;">
    <img src="images/about/profile.jpg" alt="Lina Sangeun Lee" style="width: 100%; height: 100%; object-fit: cover;">
</div>
```

**Or overlay monogram on photo:**
```html
<div class="about-visual" style="background-image: url('images/about/profile.jpg'); background-size: cover; background-position: center;">
    <div class="about-monogram" style="background: rgba(30, 58, 71, 0.6); width: 100%; height: 100%; display: flex; align-items: center; justify-content: center;">
        LSL
    </div>
</div>
```

---

## 🎥 5. ADDING VIDEO SECTIONS

### Add a video showcase in projects:

```html
<!-- Add this inside a project-info section -->
<div style="margin-top: 2rem; width: 100%; aspect-ratio: 16/9; background: #000; border-radius: 8px; overflow: hidden;">
    <video controls style="width: 100%; height: 100%;">
        <source src="videos/projects/kittae-demo.mp4" type="video/mp4">
        <source src="videos/projects/kittae-demo.webm" type="video/webm">
        Your browser does not support video playback.
    </video>
</div>
```

### Add background video to hero:

```html
<!-- Replace hero-bg-shape with this -->
<div style="position: absolute; top: 0; right: 0; width: 70%; height: 100%; overflow: hidden; z-index: 0; opacity: 0.3;">
    <video autoplay loop muted playsinline style="width: 100%; height: 100%; object-fit: cover;">
        <source src="videos/hero/background.mp4" type="video/mp4">
    </video>
</div>
```

---

## 📸 6. IMAGE GALLERY / LIGHTBOX

### Add clickable image gallery to a project:

```html
<!-- Add this CSS to your <style> section -->
<style>
.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
    margin: 2rem 0;
}

.gallery img {
    width: 100%;
    aspect-ratio: 4/3;
    object-fit: cover;
    cursor: pointer;
    transition: transform 0.3s ease;
}

.gallery img:hover {
    transform: scale(1.05);
}

/* Lightbox */
.lightbox {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background: rgba(0, 0, 0, 0.9);
    z-index: 10000;
    align-items: center;
    justify-content: center;
    cursor: pointer;
}

.lightbox img {
    max-width: 90%;
    max-height: 90%;
    object-fit: contain;
}
</style>

<!-- Add this HTML in your project section -->
<div class="gallery">
    <img src="images/projects/persona-1.jpg" alt="Persona 1" onclick="openLightbox(this.src)">
    <img src="images/projects/persona-2.jpg" alt="Persona 2" onclick="openLightbox(this.src)">
    <img src="images/projects/persona-3.jpg" alt="Persona 3" onclick="openLightbox(this.src)">
    <img src="images/projects/persona-4.jpg" alt="Persona 4" onclick="openLightbox(this.src)">
    <img src="images/projects/persona-5.jpg" alt="Persona 5" onclick="openLightbox(this.src)">
    <img src="images/projects/persona-6.jpg" alt="Persona 6" onclick="openLightbox(this.src)">
</div>

<div class="lightbox" id="lightbox" onclick="closeLightbox()">
    <img src="" alt="Full size" id="lightbox-img">
</div>

<!-- Add this JavaScript at the end of your <script> section -->
<script>
function openLightbox(src) {
    document.getElementById('lightbox').style.display = 'flex';
    document.getElementById('lightbox-img').src = src;
}

function closeLightbox() {
    document.getElementById('lightbox').style.display = 'none';
}
</script>
```

---

## 🎬 7. ANIMATED PROJECT PREVIEWS

### Add hover video preview:

```html
<div class="project-visual" style="position: relative;">
    <img src="images/projects/kittae-thumbnail.jpg" alt="KITTAE Project" class="project-thumbnail" style="width: 100%; height: 100%; object-fit: cover;">
    <video class="project-video" loop muted style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: cover; opacity: 0; transition: opacity 0.5s;">
        <source src="videos/projects/kittae-preview.mp4" type="video/mp4">
    </video>
</div>

<!-- Add this JavaScript -->
<script>
document.querySelectorAll('.project-visual').forEach(visual => {
    const video = visual.querySelector('.project-video');
    if (video) {
        visual.addEventListener('mouseenter', () => {
            video.style.opacity = '1';
            video.play();
        });
        visual.addEventListener('mouseleave', () => {
            video.style.opacity = '0';
            video.pause();
            video.currentTime = 0;
        });
    }
});
</script>
```

---

## 💡 BEST PRACTICES

### Image Optimization:
1. **Compress images** before uploading (use tinypng.com or squoosh.app)
2. **Recommended sizes:**
   - Hero images: 1200px × 1200px
   - Project images: 1600px × 1200px
   - Sample images: 800px × 600px
   - Profile photos: 800px × 800px

### Video Optimization:
1. **Compress videos** (use HandBrake or online tools)
2. **Recommended formats:** MP4 (H.264) and WebM
3. **Keep file size under 10MB** for web
4. **Use poster images** for videos:
   ```html
   <video poster="images/video-thumbnail.jpg" controls>
       <source src="videos/demo.mp4" type="video/mp4">
   </video>
   ```

### Loading Performance:
```html
<!-- Add lazy loading to images -->
<img src="images/sample.jpg" loading="lazy" alt="Description">

<!-- Add multiple resolutions (responsive images) -->
<img 
    srcset="images/sample-400.jpg 400w,
            images/sample-800.jpg 800w,
            images/sample-1200.jpg 1200w"
    sizes="(max-width: 640px) 400px,
           (max-width: 1024px) 800px,
           1200px"
    src="images/sample-800.jpg"
    alt="Description"
    loading="lazy">
```

---

## 🚀 QUICK START

1. **Place your images** in the `images/` folders
2. **Name them clearly:** `persona-research-1.jpg`, `kittae-homepage.jpg`
3. **Update the HTML** by replacing `<div class="sample-text">` with `<img src="...">`
4. **Test locally** before deploying
5. **Check file sizes** - aim for under 500KB per image

Need help with a specific section? Let me know!