---
title: Yoyo Group API Documentation
---

<div class="yoyo-hero">
  <h1>Welcome to the Yoyo Group API Documentation</h1>
  <p>Integrate with our APIs to enhance your applications.</p>
</div>

<div class="yoyo-api-grid">
  <a class="yoyo-api-card" href="/pos/">
    <div class="yoyo-api-card__head">
      <div class="yoyo-icon yoyo-blue">▣</div>
      <h3>POS API</h3>
    </div>
    <div class="yoyo-api-card__body">Integrate with Point of Sale services</div>
  </a>

  <a class="yoyo-api-card" href="/cvs/">
    <div class="yoyo-api-card__head">
      <div class="yoyo-icon yoyo-orange">⌂</div>
      <h3>CVS Issuer API</h3>
    </div>
    <div class="yoyo-api-card__body">Manage retailer and coupon services</div>
  </a>

  <a class="yoyo-api-card" href="/vsp/">
    <div class="yoyo-api-card__head">
      <div class="yoyo-icon yoyo-navy">◉</div>
      <h3>VSP API</h3>
    </div>
    <div class="yoyo-api-card__body">Transaction processing endpoints</div>
  </a>

  <a class="yoyo-api-card" href="/earn-gateway/">
    <div class="yoyo-api-card__head">
      <div class="yoyo-icon yoyo-sky">☁</div>
      <h3>Earn Gateway API</h3>
    </div>
    <div class="yoyo-api-card__body">Event and rewards system</div>
  </a>
</div>

<div class="yoyo-section-grid">
  <section class="yoyo-preview yoyo-preview--blue">
    <div class="yoyo-preview__head">
      <h2>POS API</h2>
      <p>Point of Sale API Integration</p>
    </div>
    <div class="yoyo-preview__body">
      <div class="yoyo-preview__sidebar">
        <a class="current" href="/pos/">Transaction Requests</a>
        <a href="/pos/quickstart/">Quick Start</a>
        <a href="/pos/flows/">Transaction Flow</a>
        <a href="/pos/reference/">API Reference</a>
      </div>
      <div class="yoyo-preview__content">
        <h3>Transaction Requests</h3>
        <div class="yoyo-methodline"><span class="yoyo-badge yoyo-badge--blue">POST</span><span>/wigroup-transactionengine/pos-providers/transaction</span></div>
        <pre><code>type: PAYMENT
totalAmount: 5000
basketAmount: 5000
token.type: WICODE</code></pre>
      </div>
    </div>
  </section>

  <section class="yoyo-preview yoyo-preview--red">
    <div class="yoyo-preview__head">
      <h2>CVS Issuer API</h2>
      <p>Retailer &amp; Coupon Services</p>
    </div>
    <div class="yoyo-preview__body">
      <div class="yoyo-preview__sidebar">
        <a class="current" href="/cvs/">Introduction</a>
        <a href="/cvs/quickstart/">Quick Start</a>
        <a href="/cvs/flows/">Flows</a>
        <a href="/cvs/reference/">API Reference</a>
      </div>
      <div class="yoyo-preview__content">
        <h3>Get Retailers</h3>
        <div class="yoyo-methodline"><span class="yoyo-badge yoyo-badge--blue">GET</span><span>/retailers</span></div>
        <pre><code>{
  id: 123,
  name: "Retailer A"
}</code></pre>
      </div>
    </div>
  </section>

  <section class="yoyo-preview yoyo-preview--green">
    <div class="yoyo-preview__head">
      <h2>VSP API</h2>
      <p>Transaction Processing</p>
    </div>
    <div class="yoyo-preview__body">
      <div class="yoyo-preview__sidebar">
        <a class="current" href="/vsp/">Transactions</a>
        <a href="/vsp/quickstart/">Quick Start</a>
        <a href="/vsp/flows/">Flows</a>
        <a href="/vsp/reference/">API Reference</a>
      </div>
      <div class="yoyo-preview__content">
        <h3>Transaction Processing</h3>
        <div class="yoyo-methodline"><span class="yoyo-badge yoyo-badge--blue">POST</span><span>/wigroup-transactionengine/vsp/transactions</span></div>
        <pre><code>wiTrxId: 987654
totalAmountProcessed: 5000
amountToSettle: 5000</code></pre>
      </div>
    </div>
  </section>

  <section class="yoyo-preview yoyo-preview--pink">
    <div class="yoyo-preview__head">
      <h2>Earn Gateway API</h2>
      <p>Event &amp; Rewards API</p>
    </div>
    <div class="yoyo-preview__body">
      <div class="yoyo-preview__sidebar">
        <a class="current" href="/earn-gateway/">Event Trigger</a>
        <a href="/earn-gateway/quickstart/">Quick Start</a>
        <a href="/earn-gateway/flows/">Flows</a>
        <a href="/earn-gateway/reference/">API Reference</a>
      </div>
      <div class="yoyo-preview__content">
        <h3>Post Event</h3>
        <div class="yoyo-methodline"><span class="yoyo-badge yoyo-badge--red">POST</span><span>/api/earngateway/channel/events/transactional</span></div>
        <pre><code>event.reference: UUID
customer.type: ALIAS
store.type: WIGROUP</code></pre>
      </div>
    </div>
  </section>
</div>

## Shared concepts

<div class="yoyo-links">
  <a href="/shared/authentication/">Authentication</a>
  <a href="/shared/environments/">Environments</a>
  <a href="/shared/errors/">Errors</a>
</div>
