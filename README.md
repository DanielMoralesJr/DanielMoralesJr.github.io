# DanielMoralesJr.github.io* 
{
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.65;
  max-width: 1050px;
  margin: 0 auto;
  padding: 3rem 1.5rem 5rem;
}

/* Top Centered Name */
.site-header {
  text-align: center;
  margin-bottom: 3.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid #e2e8f0;
}

.site-header h1 {
  font-size: 3.2rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: #0f172a;
}

.site-header .subtitle {
  font-size: 1.1rem;
  color: #475569;
  margin-top: 0.4rem;
}

/* Intro Section: Bio Left, Image Right */
.intro-section {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 3rem;
  align-items: center;
  margin-bottom: 4.5rem;
}

.intro-text h2 {
  font-size: 1.35rem;
  color: #1e293b;
  margin-bottom: 0.5rem;
  margin-top: 1.25rem;
}

.intro-text h2:first-child {
  margin-top: 0;
}

.intro-text p {
  color: #334155;
  font-size: 1rem;
}

.social-links {
  margin-top: 1.5rem;
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.social-links a {
  display: inline-block;
  padding: 0.5rem 1rem;
  background-color: #0f172a;
  color: #ffffff;
  text-decoration: none;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 500;
  transition: background-color 0.2s ease;
}

.social-links a:hover {
  background-color: #2563eb;
}

.intro-image img {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: 12px;
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.1);
  background-color: #e2e8f0;
}

/* Projects Gallery Section */
.projects-section h2 {
  font-size: 1.8rem;
  margin-bottom: 1.5rem;
  color: #0f172a;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  gap: 1.75rem;
}

.project-card {
  display: block;
  text-decoration: none;
  color: inherit;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 14px 28px rgba(15, 23, 42, 0.1);
}

.project-card-img-wrap {
  overflow: hidden;
  height: 220px;
  background-color: #e2e8f0;
}

.project-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.35s ease;
}

.project-card:hover img {
  transform: scale(1.04);
}

.project-card-info {
  padding: 1.25rem;
}

.project-card-info h3 {
  font-size: 1.15rem;
  margin-bottom: 0.35rem;
  color: #0f172a;
}

.project-card-info p {
  font-size: 0.92rem;
  color: #475569;
}

/* Individual Project Detail Pages */
.back-link {
  display: inline-block;
  margin-bottom: 2rem;
  color: #2563eb;
  text-decoration: none;
  font-weight: 600;
}

.back-link:hover {
  text-decoration: underline;
}

.project-header {
  margin-bottom: 2rem;
}

.project-header h1 {
  font-size: 2.3rem;
  margin-bottom: 0.6rem;
}

.project-meta {
  color: #475569;
  font-size: 0.95rem;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  padding: 0.85rem 1.15rem;
  border-radius: 8px;
  margin-top: 1rem;
}

.project-hero {
  width: 100%;
  max-height: 460px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 2.5rem;
  background-color: #e2e8f0;
}

.detail-section {
  margin-bottom: 2.5rem;
}

.detail-section h2 {
  font-size: 1.45rem;
  margin-bottom: 0.6rem;
  color: #0f172a;
}

.detail-section p {
  color: #334155;
  margin-bottom: 0.8rem;
}

/* In-Depth Project Image Gallery */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
  margin-top: 1.25rem;
}

.gallery-grid figure {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  overflow: hidden;
}

.gallery-grid img {
  width: 100%;
  height: 230px;
  object-fit: cover;
  display: block;
  background-color: #e2e8f0;
}

.gallery-grid figcaption {
  padding: 0.85rem 1rem;
  font-size: 0.88rem;
  color: #475569;
}

/* Mobile Layout */
@media (max-width: 768px) {
  .site-header h1 {
    font-size: 2.3rem;
  }

  .intro-section {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .intro-image {
    order: -1; /* Places photo above bio on small screens */
    max-width: 340px;
    margin: 0 auto;
  }
}
