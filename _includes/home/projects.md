<article class="project-entry" aria-labelledby="ece284-title">
  <{{ include.heading }} id="ece284-title" class="project-title">Versatile and Scalable Systolic Array Accelerator</{{ include.heading }}>
  <p class="project-context">ECE 284 Final Project · UC San Diego · Fall 2026</p>

  <p>Our team built an 8×8 systolic array with 4‑bit weights and activations (W4A4). It passed our VGG16 convolution tests on a Zynq-7020 FPGA at 50 and 100&nbsp;MHz.</p>

  <p>I mapped <strong>all 22 BERT-tiny matrix products</strong> onto the same array without changing its RTL. For attention, I loaded each sentence’s keys and values as weights. In simulation, all 921,280 outputs across 10 sentences matched the integer reference.</p>

  <figure class="project-benchmark">
    <figcaption>I added a controller to each core to reduce contention on the shared command port. For a convolution with 32 output channels, scaling from one to four cores yielded a <strong>3.42× speedup</strong> in RTL simulation.</figcaption>
    <div class="project-cycles">
      <strong>Cycles per convolution</strong>
      <ul role="list">
        <li>1 core <span style="--cycles: 9120"></span> 9,120</li>
        <li>2 cores <span style="--cycles: 4818"></span> 4,818</li>
        <li>4 cores <span style="--cycles: 2667"></span> 2,667</li>
      </ul>
    </div>
  </figure>

  <p class="project-links"><a class="project-button" href="{{ '/projects/systolic-array/' | relative_url }}">View the systolic array animation</a></p>
</article>
