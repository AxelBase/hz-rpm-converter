<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar sticky-top">
  <nav class="container d-flex justify-content-between align-items-center py-3 bubbly-nav shadow-sm">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 40px;" class="me-2" />
        <span class="fw-bold fs-3 brand-text">AxelBase</span>
      </a>

      <div class="position-relative ms-2" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-4 py-2"
          on:click={toggleDropdown}
          aria-label="Support options"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
            <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
          </svg>
          <span class="d-none d-sm-inline fw-semibold">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$3</span> <span>Small Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$5</span> <span>Medium Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$10</span> <span>Large Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
              Custom Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase" on:click={closeDropdown} class="custom-amount crypto">
              Bitcoin
            </a>
          </div>
        {/if}
      </div>
    </div>

    <ul class="nav-links d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
      <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main>
  <slot />
</main>

<footer class="custom-footer relative py-4">
  <div class="container">
    <div class="bubbly-footer shadow-sm d-flex flex-column flex-md-row justify-content-between align-items-center text-muted small px-4 py-3">
      <p class="m-0">© {currentYear} AxelBase Hz to RPM Converter</p>
      <div class="d-flex gap-4 mt-2 mt-md-0">
        <a href="{base}/privacy" class="text-decoration-none footer-link">Privacy Policy</a>
        <a href="{base}/terms" class="text-decoration-none footer-link">Terms & Conditions</a>
      </div>
    </div>
  </div>
</footer>

<style>
  /* --- Navbar Styles --- */
  .custom-navbar {
    padding: 15px 0;
    background: transparent;
    z-index: 1050;
  }

  .bubbly-nav {
    background: rgba(255, 255, 255, 0.9);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border-radius: 50px;
    padding-left: 30px;
    padding-right: 30px;
    border: 1px solid rgba(255, 164, 32, 0.1);
  }

  .brand-text {
    color: var(--brand-orange);
    letter-spacing: -1px;
    font-family: 'Poppins', sans-serif;
  }

  .nav-link-custom {
    color: var(--text-dark);
    font-weight: 600;
    text-decoration: none;
    position: relative;
    padding: 5px 10px;
    transition: all 0.3s ease;
  }

  .nav-link-custom:hover {
    color: var(--brand-orange);
    background: var(--brand-light-orange);
    border-radius: 12px;
  }

  .bmac-button {
    background: var(--brand-orange);
    border-radius: 30px;
    font-size: 0.9rem;
    transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .bmac-button:hover {
    background: var(--brand-orange-hover);
    transform: scale(1.05) translateY(-2px);
    box-shadow: 0 5px 15px rgba(255, 164, 32, 0.4);
  }

  .bmac-dropdown {
    position: absolute;
    top: 110%;
    left: 0;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
    overflow: hidden;
    z-index: 1000;
    border: 1px solid #eee;
  }

  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--text-dark);
    text-decoration: none;
    transition: background 0.2s;
  }

  .bmac-dropdown a:hover {
    background: var(--brand-light-orange);
    color: var(--brand-orange);
  }

  .amount {
    font-weight: 700;
    color: var(--brand-orange);
  }

  .custom-amount {
    border-top: 1px solid #eee;
    font-weight: 600;
    text-align: center;
    display: block !important;
  }

  /* --- Footer Styles --- */
  .custom-footer {
    background: transparent;
  }

  .bubbly-footer {
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    border-radius: var(--radius-bubbly, 25px); /* Uses your global bubbly radius */
    border: 1px solid rgba(0, 0, 0, 0.05);
    transition: all 0.3s ease;
  }

  .bubbly-footer:hover {
    border-color: rgba(255, 164, 32, 0.2);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05) !important;
  }

  .footer-link {
    color: #6c757d;
    font-weight: 500;
    padding: 4px 12px;
    border-radius: 10px;
    transition: all 0.2s ease;
  }

  .footer-link:hover {
    color: var(--brand-orange);
    background: var(--brand-light-orange);
  }
</style>