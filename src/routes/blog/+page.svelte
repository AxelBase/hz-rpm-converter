<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Understanding the Basic Hz to RPM Relationship',
      description: 'Learn why frequency in Hertz directly translates to rotational speed in RPM and the fundamental formula behind every conversion.'
    },
    {
      href: '/blog/posts/post2',
      title: 'The Mathematics of Precise Conversion',
      description: 'Explore the exact calculation RPM = Hz × 60 and why displaying five decimal places ensures engineering-grade accuracy.'
    },
    {
      href: '/blog/posts/post3',
      title: 'Live Bidirectional Conversion Explained',
      description: 'How real-time updates work when typing in either Hz or RPM field, and the importance of instant feedback for practical use.'
    },
    {
      href: '/blog/posts/post4',
      title: 'Applications in Electric Motors and VFDs',
      description: 'How technicians use Hz to RPM conversion when working with variable frequency drives and AC induction motors.'
    },
    {
      href: '/blog/posts/post5',
      title: 'Synchronous Speed and Real-World Slip',
      description: 'Understanding the difference between theoretical synchronous RPM and actual motor speed due to slip.'
    },
    {
      href: '/blog/posts/post6',
      title: 'Precision Matters: Why Five Decimal Places',
      description: 'The impact of rounding errors in frequency-to-speed calculations and how high-precision output improves reliability.'
    },
    {
      href: '/blog/posts/post7',
      title: 'Practical Scenarios for Hz ↔ RPM Conversion',
      description: 'Common use cases in pumps, fans, turbines, tachometers, and vibration analysis where quick accurate conversion is essential.'
    }
  ];
</script>

<svelte:head>
  <title>Blog | Hz to RPM Converter Insights</title>
  <meta name="description" content="Technical articles and guides on frequency to rotational speed conversion, precision calculations, and practical engineering applications." />
</svelte:head>

<div class="container py-5 blog-index">
  <header class="blog-header text-center" in:fly={{ y: -20, duration: 600 }}>
    <h1 class="display-4 fw-bold">
      <i class="bi bi-journal-richtext"></i> Blog: Hz to RPM Insights
    </h1>
    <p class="subtitle mt-3">
      In-depth technical articles explaining the science, mathematics, and real-world applications of converting between Hertz and Revolutions Per Minute. 
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
          <div class="card-body d-flex flex-column p-4">
            <h2 class="post-title">{post.title}</h2>
            <p class="post-description flex-grow-1">{post.description}</p>
            <div class="read-more-container mt-auto">
              <span class="read-more">Read Article &rarr;</span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 4rem;
    padding-bottom: 6rem;
  }

  .blog-header {
    margin-bottom: 4rem;
  }

  .blog-header h1 {
    color: var(--brand-orange);
    letter-spacing: -1px;
  }

  .subtitle {
    font-size: 1.15rem;
    color: #666;
    max-width: 800px;
    margin: 0 auto;
    line-height: 1.6;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    /* Using your bubbly variables from app.css */
    border-radius: var(--radius-bubbly);
    background: #ffffff;
    border: 1px solid rgba(255, 164, 32, 0.1);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .post-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(255, 164, 32, 0.15);
    border-color: var(--brand-orange);
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--text-dark);
    margin-bottom: 1rem;
    line-height: 1.3;
    transition: color 0.3s ease;
  }

  .post-card:hover .post-title {
    color: var(--brand-orange);
  }

  .post-description {
    font-size: 0.95rem;
    color: #555;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more {
    color: var(--brand-orange);
    font-weight: 700;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    transition: all 0.3s ease;
    display: inline-block;
  }

  .post-card:hover .read-more {
    transform: translateX(8px);
  }

  /* Responsive tweaks */
  @media (max-width: 768px) {
    .blog-header h1 {
      font-size: 2.2rem;
    }
  }
</style>