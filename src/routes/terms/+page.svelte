<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | Hz to RPM Converter</title>
	<meta name="description" content="Read the Terms and Conditions for using the Hz to RPM Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | Hz to RPM Converter" />
	<meta property="og:description" content="Read the Terms and Conditions for using the Hz to RPM Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 05, 2026</p>

		<p>Welcome to the <strong>Hz to RPM Converter</strong>. These Terms and Conditions govern your use of this free, client-side web utility. By accessing or using the tool, you agree to be bound by these terms. Please read them carefully.</p>

		<h2>1. Description of Service</h2>
		<p>The Hz to RPM Converter is a lightweight, browser-based tool that provides <strong>live bidirectional conversion</strong> between Hertz (Hz) and Revolutions Per Minute (RPM) with five decimal places of precision. The entire application runs locally in your browser and requires no account, registration, or data submission.</p>

		<h2>2. Acceptable Use</h2>
		<p>You may use the converter for any lawful purpose, including personal, educational, and professional engineering tasks. You agree not to use the tool in any way that could damage, disable, or impair its functionality or interfere with other users.</p>

		<h2>3. Accuracy and Limitations</h2>
		<p>While we strive for high accuracy, the tool is provided <strong>as is</strong> without any warranties. Calculations are based on the standard formula <em>RPM = Hz × 60</em> and <em>Hz = RPM ÷ 60</em>. Results should be verified independently for critical applications. We are not responsible for any decisions, damages, or losses resulting from the use of converted values.</p>

		<h2>4. Privacy</h2>
		<p>Your privacy is important to us. As detailed in our <strong>Privacy Policy</strong>, the tool collects no personal data and performs all processing client-side. Please refer to the Privacy Policy for complete details.</p>

		<h2>5. Intellectual Property</h2>
		<p>The design, layout, and code of the Hz to RPM Converter are protected by copyright. You may not copy, modify, distribute, or create derivative works of the application without prior written permission, except for personal, non-commercial use of the tool itself.</p>

		<h2>6. Disclaimers</h2>
		<p>The service is provided on an <strong>“as available”</strong> and <strong>“as is”</strong> basis. We do not guarantee uninterrupted access, perfect accuracy, or suitability for any particular purpose. Use of the converter is at your own risk.</p>

		<h2>7. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the tool. This includes any errors in conversion results or decisions made based on those results.</p>

		<h2>8. Changes to Terms</h2>
		<p>We reserve the right to update these Terms and Conditions at any time. Continued use of the converter after changes are posted constitutes your acceptance of the new terms.</p>

		<h2>9. Governing Law</h2>
		<p>These terms are governed by the laws of the jurisdiction in which the site is hosted. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

		<h2>10. Contact</h2>
		<p>If you have questions about these Terms and Conditions, please contact us through the channels provided on the website.</p>

		<p class="italic-note">Thank you for using the <strong>Hz to RPM Converter</strong>. We hope this simple, accurate, and privacy-respecting tool serves your frequency-to-speed conversion needs effectively.</p>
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

	.prose .italic-note {
		font-style: italic;
		color: #6c757d;
		text-align: center;
		margin-top: 3rem;
	}
</style>