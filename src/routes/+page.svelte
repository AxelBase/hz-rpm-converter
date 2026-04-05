<script>
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    let hz = '';
    let rpm = '';

    function updateFromHz() {
        if (hz === '' || isNaN(Number(hz))) {
            rpm = '';
        } else {
            const value = Number(hz) * 60;
            rpm = value.toFixed(5);
        }
    }

    function updateFromRpm() {
        if (rpm === '' || isNaN(Number(rpm))) {
            hz = '';
        } else {
            const value = Number(rpm) / 60;
            hz = value.toFixed(5);
        }
    }
</script>

<svelte:head>
	<title>Hz to RPM Converter - Precise Live Frequency to Speed Conversion</title>
	<meta name="description" content="Free online Hz to RPM converter with live bidirectional updates and exact five decimal places precision. Ideal for engineers, technicians, and motor applications." />
	<meta property="og:title" content="Hz to RPM Converter - Precise Live Frequency to Speed Conversion" />
	<meta property="og:description" content="Free online Hz to RPM converter with live bidirectional updates and exact five decimal places precision. Ideal for engineers, technicians, and motor applications." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="robots" content="index, follow" />
</svelte:head>

<section id="home" class="py-5 mt-4" in:fade={{ duration: 800 }}>
    <div class="container">
        <div class="text-center mb-5">
            <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-orange)">
                Hz ↔ RPM Converter
            </h1>
            <p class="text-muted mx-auto" style="max-width: 600px;">
                Smooth, bubbly, and precise. Live bidirectional conversion for your engineering needs.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-5">
                <div class="card p-4 p-md-5" in:fly={{ y: 50, duration: 1000 }}>
                    
                    <div class="mb-4">
                        <label for="hz-input" class="form-label fw-bold small text-uppercase">Hertz (Hz)</label>
                        <input
                            id="hz-input"
                            type="number"
                            class="form-control form-control-lg bubbly-input"
                            placeholder="0.00000"
                            bind:value={hz}
                            on:input={updateFromHz}
                            step="any"
                        />
                    </div>

                    <div class="text-center my-2">
                        <div class="swap-icon">⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="rpm-input" class="form-label fw-bold small text-uppercase">RPM</label>
                        <input
                            id="rpm-input"
                            type="number"
                            class="form-control form-control-lg bubbly-input"
                            placeholder="0.00000"
                            bind:value={rpm}
                            on:input={updateFromRpm}
                            step="any"
                        />
                    </div>

                    <div class="formula-pill">
                        1 Hz = 60 RPM
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- About Section -->
<section id="about" class="py-5 bg-white">
	<div class="container">
		<div class="row justify-content-center">
			<div class="col-lg-10">
				<h2 class="fw-bold text-center mb-4">About the Hz to RPM Converter</h2>
				
				<p>The <strong>Hz to RPM Converter</strong> is a lightweight, fully client-side web utility designed for engineers, technicians, maintenance professionals, and anyone working with rotating machinery. It delivers instant, bidirectional conversion between Hertz (frequency) and Revolutions Per Minute (RPM) with uncompromising precision — always displaying results to exactly five decimal places.</p>

				<p>Built as a static, privacy-focused tool, the converter runs entirely in your browser. No data is collected, no servers are involved, and no tracking occurs. This design ensures maximum speed, reliability, and user privacy while meeting the demands of real-world technical work.</p>

				<h3>Why This Tool Exists</h3>
				<p>Frequency in Hertz and rotational speed in RPM are fundamental measurements across industries. From variable frequency drives (VFDs) controlling AC motors to pumps, fans, turbines, conveyors, and vibration analysis, professionals constantly need to switch between these units. Manual calculations or basic calculators often lack the precision and responsiveness required in the field.</p>

				<p>Our tool addresses this need by providing live updates: type in either field and the opposite value updates instantly. The clean, mobile-friendly interface with large centered inputs makes it comfortable to use on desktop or smartphone during maintenance rounds or commissioning work.</p>

				<h3>Core Technical Strengths</h3>
				<p>The converter uses the exact mathematical relationship <em>RPM = Hz × 60</em> and <em>Hz = RPM ÷ 60</em>. Results are formatted to five decimal places to reveal subtle variations that rounded values might hide. This level of precision supports calibration, troubleshooting, performance trending, and predictive maintenance.</p>

				<p>Whether you work with 50 Hz or 60 Hz power systems, two-pole or multi-pole motors, or need to account for real-world slip, the tool gives you accurate, immediate answers. It complements the detailed technical articles in our blog, which explore synchronous speed, slip, VFD applications, and why decimal precision matters in engineering practice.</p>

				<p>The project follows a minimalist philosophy: no accounts, no ads, no unnecessary features. Just a fast, accurate, and trustworthy converter that works offline once loaded. It is deployed as a static site on GitHub Pages, ensuring high availability and fast loading times worldwide.</p>

				<p class="text-center mt-5"><em>Precision in every conversion. Privacy in every use.</em></p>
			</div>
		</div>
	</div>
</section>

<!-- How to Use Section -->
<section id="how-to-use" class="py-5" style="background: var(--brand-light-orange)">
	<div class="container">
		<div class="row justify-content-center">
			<div class="col-lg-10">
				<h2 class="fw-bold text-center mb-4">How to Use the Hz to RPM Converter</h2>
				
				<p>Using the converter is straightforward and designed for speed in real technical environments. The interface features two large input fields — one for Hertz (Hz) and one for Revolutions Per Minute (RPM) — with live bidirectional conversion.</p>

				<h3>Step-by-Step Guide</h3>
				<p>Simply click or tap into either field and start typing a numeric value. As soon as you enter or change a number, the opposite field updates instantly with the precise result formatted to five decimal places. No buttons to press, no page reloads, and no waiting.</p>

				<p><strong>From Hz to RPM:</strong> Enter a frequency value (for example, 50 or 29.75). The RPM field will immediately show the equivalent rotational speed (3000.00000 or 1785.00000). This is especially useful when setting a variable frequency drive to achieve a target motor speed.</p>

				<p><strong>From RPM to Hz:</strong> Enter a rotational speed measured by a tachometer or read from equipment specifications. The Hz field instantly displays the corresponding frequency. Technicians often use this direction when verifying that a motor’s actual speed matches the expected value for the current drive frequency.</p>

				<h3>Practical Tips for Best Results</h3>
				<p>Use the tool on any modern browser — desktop or mobile. The responsive design ensures comfortable viewing even on smaller screens. Because everything runs locally, the converter works offline after the initial page load, making it reliable in areas with limited internet access.</p>

				<p>For critical work, always cross-check important values with calibrated instruments. The five-decimal precision helps you spot small discrepancies that could indicate mechanical slip, drive configuration issues, or sensor drift. You can quickly test “what-if” scenarios by adjusting one field and watching the live response in the other.</p>

				<p>Clear either field to reset the opposite value. Non-numeric input is handled gracefully — the result field simply clears without errors. The swap indicator in the center visually reinforces the bidirectional nature of the tool.</p>

				<p>Many users keep the converter open in a browser tab during commissioning, troubleshooting, or routine maintenance. Its simplicity and instant feedback reduce cognitive load and help maintain focus on the equipment rather than on calculations.</p>

				<p class="text-center mt-5"><em>Enter a value. See the result instantly. Work with confidence.</em></p>
			</div>
		</div>
	</div>
</section>

<!-- FAQ Section -->
<section id="faq" class="py-5 bg-white">
	<div class="container">
		<div class="row justify-content-center">
			<div class="col-lg-10">
				<h2 class="fw-bold text-center mb-5">Frequently Asked Questions</h2>
				
				<div class="accordion" id="faqAccordion">
					
					<div class="accordion-item mb-3">
						<h3 class="accordion-header">
							<button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
								Is the Hz to RPM Converter completely free?
							</button>
						</h3>
						<div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
							<div class="accordion-body">
								Yes, the tool is completely free with no hidden limits, registrations, or advertisements. It is developed as a public utility to help engineers and technicians perform accurate conversions quickly.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3">
						<h3 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
								Why does the converter show exactly five decimal places?
							</button>
						</h3>
						<div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
							<div class="accordion-body">
								Five decimal places provide engineering-grade precision that reveals small but meaningful differences in frequency or speed. This level of detail is valuable for calibration, vibration analysis, performance trending, and diagnosing subtle issues in motors and drives.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3">
						<h3 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
								Does the tool collect any of my data?
							</button>
						</h3>
						<div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
							<div class="accordion-body">
								No. The converter is fully client-side and stateless. All calculations happen in your browser. We do not collect inputs, usage data, IP addresses, or any personal information. Your privacy is fully protected.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3">
						<h3 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
								Can I use it offline?
							</button>
						</h3>
						<div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
							<div class="accordion-body">
								Yes. Once the page loads, the converter works offline because all logic runs locally in JavaScript. This makes it reliable in industrial environments or areas with poor connectivity.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3">
						<h3 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
								How accurate is the conversion?
							</button>
						</h3>
						<div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
							<div class="accordion-body">
								The tool uses the exact standard formulas (RPM = Hz × 60 and Hz = RPM ÷ 60) with floating-point precision formatted to five decimal places. While browser math is highly accurate for this purpose, always verify critical applications with calibrated instruments.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3">
						<h3 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
								What devices and browsers does it support?
							</button>
						</h3>
						<div id="faq6" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
							<div class="accordion-body">
								The converter works on any modern browser (Chrome, Firefox, Safari, Edge) on desktop, tablet, or mobile phones. The responsive design ensures a good experience across screen sizes.
							</div>
						</div>
					</div>

				</div>

				<p class="text-center mt-5 text-muted"><em>Still have questions? Feel free to reach out or explore the detailed technical articles in our blog.</em></p>
			</div>
		</div>
	</div>
</section>

<style>

.accordion-button {
		font-weight: 600;
	}
	.accordion-body {
		line-height: 1.7;
	}
    .bubbly-input {
        border: 2px solid #eee;
        border-radius: 15px;
        text-align: center;
        padding: 15px;
        font-weight: 600;
    }

    .bubbly-input:focus {
        border-color: var(--brand-orange);
        box-shadow: 0 0 0 4px rgba(255, 164, 32, 0.2);
    }

    .swap-icon {
        width: 45px;
        height: 45px;
        background: var(--brand-orange);
        color: white;
        border-radius: 50%;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        font-size: 1.4rem;
        box-shadow: 0 4px 15px rgba(255, 164, 32, 0.3);
    }

    .formula-pill {
        background: var(--brand-light-orange);
        color: var(--brand-orange);
        padding: 8px 20px;
        border-radius: 50px;
        font-weight: 700;
        display: inline-block;
        margin: 0 auto;
        text-align: center;
        font-size: 0.9rem;
    }

    section {
        min-height: 40vh;
        display: flex;
        align-items: center;
    }
</style>