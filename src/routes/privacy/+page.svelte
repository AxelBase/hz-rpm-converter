<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | Hz to RPM Converter</title>
	<meta name="description" content="Learn how the Hz to RPM Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:title" content="Privacy Policy | Hz to RPM Converter" />
	<meta property="og:description" content="Learn how the Hz to RPM Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 05, 2026</p>

		<p>Welcome to the <strong>Hz to RPM Converter</strong>, a simple and accurate client-side web utility. This Privacy Policy explains our practices regarding the collection, use, and protection of any information when you use our tool. We are strongly committed to user privacy and operate on a strict <strong>privacy-first principle</strong>.</p>

		<p>Because the converter runs entirely in your browser, <strong>we do not collect, store, or transmit any personal data</strong>. All calculations happen locally on your device. This policy is provided for full transparency so you can understand exactly how your information is handled.</p>

		<h2>Information We Do Not Collect</h2>
		<p>The Hz to RPM Converter is designed to function without gathering any user information. We do not collect:</p>
		<ul>
			<li><strong>Personal Identifiable Information</strong> such as names, email addresses, or any other details that could identify you.</li>
			<li><strong>Usage or Technical Data</strong> including IP addresses, browser type, device information, or location.</li>
			<li><strong>Input Data</strong> – Any values you enter in the Hz or RPM fields are processed only in your browser and are never sent to our servers or any third party.</li>
			<li><strong>Analytics or Tracking Data</strong> – We do not use cookies, Google Analytics, pixels, or any tracking technologies.</li>
		</ul>
		<p>All operations are <strong>completely client-side and stateless</strong>. Your entered values remain on your device only and disappear when you close or refresh the page.</p>

		<h2>How the Tool Works</h2>
		<p>When you type a value into either the Hertz or RPM field, the conversion is performed instantly using JavaScript running in your browser. The result is displayed with five decimal places for precision. No data ever leaves your device. There is no server communication, no logging, and no storage of any kind on our end.</p>

		<p>This fully local approach makes the tool suitable for professional and sensitive engineering work where data privacy is important. You can use the converter offline once the page has loaded.</p>

		<h2>Third-Party Services and CDNs</h2>
		<p>The site uses Bootstrap via a public CDN for styling. These CDNs do not collect personal information from our users in connection with this tool. No advertising networks or analytics providers are integrated.</p>

		<h2>Cookies and Tracking</h2>
		<p>The Hz to RPM Converter <strong>does not use cookies</strong> or any form of tracking technology. Your session is completely stateless, ensuring maximum privacy.</p>

		<h2>Data Security</h2>
		<p>While we do not collect any data, we recommend that you follow good security practices on your own device, such as using updated browsers and avoiding public networks when entering sensitive calculations. We cannot be responsible for the security of data stored on your personal device.</p>

		<h2>Children’s Privacy</h2>
		<p>Our tool is intended for general users and is not directed at children under the age of 13. We do not knowingly collect information from children.</p>

		<h2>Changes to This Policy</h2>
		<p>We may occasionally update this Privacy Policy. Any changes will be posted on this page with a new effective date. We encourage you to review it periodically.</p>

		<h2>Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, please feel free to reach out via the contact information available on the site.</p>

		<p class="italic-note">By using the Hz to RPM Converter, you acknowledge and agree to this Privacy Policy. Our commitment remains clear: <strong>no data collection, no tracking, and full respect for your privacy</strong>.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		padding-top: 2rem;
		padding-bottom: 4rem;
	}
	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		margin-bottom: 2rem;
		font-size: 0.95rem;
		color: #6c757d;
		padding: 0.75rem 1.25rem;
		background-color: #f8f9fa;
		border-radius: 8px;
		border: 1px solid #e9ecef;
	}

	.breadcrumbs a {
		color: #198754;
		text-decoration: none;
		font-weight: 500;
		transition: color 0.2s ease;
	}

	.breadcrumbs a:hover {
		color: #146c43;
		text-decoration: underline;
	}

	.breadcrumbs span {
		color: #adb5bd;
		font-weight: normal;
	}

	.breadcrumbs p {
		margin: 0;
		color: #495057;
		font-weight: 600;
	}
	.prose {
		line-height: 1.8;
	}
	.prose .post-meta {
		color: #6c757d;
		font-size: 0.9rem;
		margin-bottom: 2rem;
		border-bottom: 1px solid #dee2e6;
		padding-bottom: 1rem;
	}
	.prose h1, .prose h2 {
		color: #198754;
	}
	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}
	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid #dee2e6;
		padding-bottom: 0.5rem;
	}
	.prose p {
		color: #212529;
		margin-bottom: 1.25rem;
	}
	.prose ul {
		list-style-type: '→ ';
		padding-left: 1.5rem;
		color: #212529;
	}
	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}
	.prose .italic-note {
		font-style: italic;
		color: #6c757d;
		text-align: center;
		margin-top: 3rem;
	}
</style>