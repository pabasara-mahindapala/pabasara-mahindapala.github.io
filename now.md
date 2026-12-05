---
layout: default
title: Now
permalink: /now/
description: What Pabasara Mahindapala is working on, reading, and thinking about right now.
---

<div class="now-page" itemscope itemtype="https://schema.org/WebPage">

  <div class="now-header">
    <h1 class="page-title" itemprop="name">Now</h1>
    <p class="now-meta">
      A <a href="https://nownownow.com/about" target="_blank" rel="noopener noreferrer">now page</a> - a snapshot of what I'm focused on at this point in time.
      Updated manually when things shift. <span class="now-updated">Last updated: November 2026.</span>
    </p>
  </div>

  <div class="now-grid">

    <div class="now-card">
      <div class="now-card-icon" aria-hidden="true">💼</div>
      <div class="now-card-body">
        <h2 class="now-card-label">Day job</h2>
        <p>Senior Software Engineer at <a href="https://choreolabs.com/about/team/pabasara-mahindapala/" target="_blank" rel="noopener noreferrer">Choreo Labs</a> (<a href="https://choreolabs.com/news/wso2-is-now-choreo-labs/" target="_blank" rel="noopener noreferrer">formerly WSO2</a>), focused on Identity and Access Management and enterprise integration. Most of what I know about OIDC, Oauth2, federation, and IAM comes from this work.</p>
      </div>
    </div>

    <div class="now-card">
      <div class="now-card-icon" aria-hidden="true">✍️</div>
      <div class="now-card-body">
        <h2 class="now-card-label">Writing</h2>
        <p>Working on a few articles on IAM, software architecture and Agentic AI topics.</p>
        <p>My co-authored <a href="/research/">research paper</a> was published at the APIIT International Research Conference 2026 (AIRC 2026) on 1 October and won the <strong>Best Paper Award</strong>. It maps the NHS DSP Toolkit to four AWS controls that govern who can act on patient data, not only where it is stored.</p>
        <p>Just published a guide on
        <a href="{% post_url 2026-10-16-wso2-is-scim2-mcp-server-ai-gateway %}">turning WSO2 Identity Server's SCIM 2.0 APIs into a governed MCP server</a>: if done securely, identity administration is a good fit for an AI agent, and the WSO2 AI Gateway enforces a scope check on every tool call.</p>
        <!-- <p>Before that,
        <a href="{% post_url 2026-08-16-enforcing-tenant-isolation-with-a-roslyn-analyzer %}">enforcing a tenant isolation rule with a Roslyn analyzer</a> and a breakdown of the
        <a href="{% post_url 2026-07-11-mcp-authorization-2026-07-28-changes %}">six authorization changes landed in the 2026-07-28 MCP spec</a>.</p> -->
      </div>
    </div>

    <div class="now-card">
      <div class="now-card-icon" aria-hidden="true">🔧</div>
      <div class="now-card-body">
        <h2 class="now-card-label">Building</h2>
        <p>Contributing to <a href="https://github.com/punkpeye/mcp-remote" target="_blank" rel="noopener noreferrer">mcp-remote</a>, the proxy that lets stdio-only MCP clients reach remote servers. My
        <a href="https://github.com/punkpeye/mcp-remote/pull/262" target="_blank" rel="noopener noreferrer">fix for the OAuth callback port crash (#262)</a> shipped in 0.1.39.</p>
        <p>Building an open-source Angular PDF annotation editor as a pet project. Current focus: annotation persistence reliability and page manipulation.</p>
        <!-- <p>This website - migrating from the Lanyon theme to a custom design using Jekyll data files and CSS custom properties.</p> -->
      </div>
    </div>

    <div class="now-card">
      <div class="now-card-icon" aria-hidden="true">📖</div>
      <div class="now-card-body">
        <h2 class="now-card-label">Reading</h2>
        <p>Reading the latest <a href="https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization" target="_blank" rel="noopener noreferrer">MCP authorization spec</a> and how different identity providers support it.</p>
        <p>Comparing what each provider actually implements against what the spec expects of an MCP authorization server, and where the gaps are.</p>
        <p>Alongside that, how enterprises govern AI agents once they move past pilots: who an agent is, what it is allowed to do, and who can stop it. It ties straight into <a href="https://choreolabs.com/agent-manager/" target="_blank" rel="noopener noreferrer">Choreo Labs Agent Manager</a>, open control plane for agents.</p>
        <!-- That means the OpenID Foundation's <a href="https://openid.net/openid-foundation-advances-authorization-for-the-agent-era-with-new-authzen-working-group-drafts/" target="_blank" rel="noopener noreferrer">AuthZEN profile for MCP tool authorization</a> and the <a href="https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/" target="_blank" rel="noopener noreferrer">OWASP Top 10 for Agentic Applications</a> -->
      </div>
    </div>

  </div>

  <div class="now-footer">
    <p>Want to follow along? <a href="/atom.xml">Subscribe via RSS</a> or find me on <a href="https://twitter.com/pabasara_mahi" target="_blank" rel="noopener noreferrer">Twitter</a>, <a href="https://www.linkedin.com/in/pabasara-mahindapala/" target="_blank" rel="noopener noreferrer">LinkedIn</a>, and <a href="https://medium.com/@pabasaramahindapala" target="_blank" rel="noopener noreferrer">Medium</a>.</p>
  </div>

</div>
