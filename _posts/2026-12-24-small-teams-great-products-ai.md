---
layout: post
title: "Small Teams, Great Products — Now Accelerated by AI"
date: 2026-12-24 12:00:00+0530
description: Why coordination costs and incentives favor small teams — and how AI shrinks them further.
tags: engineering-leadership ai economics small-teams
categories: engineering
related_posts: false
mermaid:
  enabled: true
  zoomable: false
chart:
  echarts: true
---

My hypothesis is simple: **small teams ship great products.** With AI, this belief has accelerated even further.

Spend enough time building software and leading engineering teams, and you inevitably confront a stubborn paradox: adding smart, capable people to a product rarely speeds it up proportionally. Past a surprisingly low threshold, roadmaps stretch, decisions slow down, and the product loses the sharp edges that made it feel coherent in the first place.

Meanwhile, the evidence behind this hypothesis is too consistent to dismiss as anomalies. WhatsApp served hundreds of millions of users with roughly fifty engineers. Instagram reached thirty million users with a team of thirteen. Closer to home in Indian fintech, Zerodha built one of the country's largest retail brokerages with a core engineering team of roughly thirty people. More recently, small, craft-focused companies like Linear and Midjourney have punched wildly above their headcount in fiercely competitive markets.

It is tempting to attribute this purely to talent density — "just hire better people." Talent matters, of course. But I think the deeper explanation is structural. Small teams outperform because of **economics and systems dynamics**: lower coordination costs, tighter incentive alignment, and faster feedback loops against reality. And for the first time in software history, AI is shifting those underlying cost curves hard enough to move the equilibrium optimal team size sharply downward.

## The Combinatorics of Coordination

Every engineer knows Fred Brooks's observation from [_The Mythical Man-Month_](https://en.wikipedia.org/wiki/The_Mythical_Man-Month): adding people to a late project makes it later. The simplest explanation is combinatorial. In a team of `n` people, the number of bilateral communication paths grows quadratically as `n(n − 1) / 2`. A team of 4 has 6 channels to keep in sync. A team of 12 has 66. A team of 40 has 780.

```echarts
{
  "title": {
    "text": "Communication Paths vs. Team Size",
    "subtext": "Bilateral channels scale quadratically as n(n − 1) / 2",
    "left": "center",
    "top": 4,
    "itemGap": 6
  },
  "tooltip": {
    "trigger": "axis"
  },
  "legend": {
    "top": 56,
    "data": ["Bilateral Channels: n(n-1)/2", "Linear Headcount (n)"]
  },
  "grid": {
    "left": "8%",
    "right": "6%",
    "top": 98,
    "bottom": 48,
    "containLabel": true
  },
  "xAxis": {
    "type": "category",
    "name": "Team Size (n)",
    "nameLocation": "middle",
    "nameGap": 28,
    "data": ["4", "8", "12", "16", "20", "24", "28", "32", "36", "40"]
  },
  "yAxis": {
    "type": "value",
    "name": "Channels",
    "splitLine": {
      "lineStyle": {
        "type": "dashed",
        "opacity": 0.25
      }
    }
  },
  "series": [
    {
      "name": "Bilateral Channels: n(n-1)/2",
      "type": "line",
      "smooth": true,
      "symbol": "circle",
      "symbolSize": 7,
      "itemStyle": {
        "color": "#ef4444"
      },
      "lineStyle": {
        "width": 3,
        "color": "#ef4444"
      },
      "areaStyle": {
        "color": "rgba(239, 68, 68, 0.10)"
      },
      "data": [6, 28, 66, 120, 190, 276, 378, 496, 630, 780],
      "markPoint": {
        "symbolSize": 44,
        "data": [
          { "name": "n=4", "coord": ["4", 6], "value": "6" },
          { "name": "n=12", "coord": ["12", 66], "value": "66" },
          { "name": "n=40", "coord": ["40", 780], "value": "780" }
        ]
      },
      "markArea": {
        "silent": true,
        "data": [
          [
            {
              "name": "Shared Context",
              "xAxis": "4",
              "itemStyle": { "color": "rgba(16, 185, 129, 0.10)" },
              "label": { "position": "insideTop", "fontSize": 11 }
            },
            { "xAxis": "8" }
          ],
          [
            {
              "name": "Coordination Tax Zone",
              "xAxis": "20",
              "itemStyle": { "color": "rgba(239, 68, 68, 0.08)" },
              "label": { "position": "insideTop", "fontSize": 11 }
            },
            { "xAxis": "40" }
          ]
        ]
      }
    },
    {
      "name": "Linear Headcount (n)",
      "type": "line",
      "symbol": "none",
      "itemStyle": {
        "color": "#94a3b8"
      },
      "lineStyle": {
        "type": "dashed",
        "width": 2,
        "color": "#94a3b8"
      },
      "data": [4, 8, 12, 16, 20, 24, 28, 32, 36, 40]
    }
  ]
}
```

_Bilateral communication paths `n(n − 1) / 2` grow quadratically as headcount increases, quickly dwarfing linear growth in team size._

Meeting count is only the visible symptom. The real tax is **context fragmentation and cognitive alignment**.

A four-person team can hold the entire product — the customer's frustration, the system's bottlenecks, the edge cases, and the business trade-offs — inside shared working memory. When someone spots a better abstraction on a Tuesday afternoon, the decision happens over a whiteboard in ten minutes.

A forty-person organization cannot share working memory, so it builds proxies for it: product requirement documents, RFCs, alignment meetings, ticket handoffs, architecture boards, and cross-team SLAs. Each artifact is a rational response to scale. Yet collectively, they introduce translation loss at every boundary. By the time an idea travels from user insight to shipped code, it has been rounded down into a compromise nobody is quite passionate about.

Great products rarely come from averaging ten reasonable perspectives. They come from coherent judgment executed end to end.

## Coase's Boundary Inside a Product Team

In 1937, economist Ronald Coase asked a deceptively simple question in [_The Nature of the Firm_](https://en.wikipedia.org/wiki/The_Nature_of_the_Firm): if markets are so efficient, why do firms exist at all? His answer was transaction costs. Firms expand up to the point where the internal cost of coordinating one more person equals the cost of obtaining that capability externally.

The same trade-off governs the size of a software team.

Historically, building an ambitious product required bundling many narrow specialists under one roof — backend, frontend, mobile, infrastructure, data engineering, QA, design, copywriting. Acquiring or executing each discipline outside a dedicated full-time hire carried high friction and fixed cost. You accepted the quadratic coordination penalty because you had no realistic alternative.

Over the past twenty years, that boundary steadily shifted. Cloud platforms replaced server rooms. Managed APIs commoditized payments, authentication, search, and observability. Open-source frameworks collapsed boilerplate. Each wave lowered the fixed cost of capabilities that used to require whole sub-teams — quietly shrinking the minimum viable headcount needed to ship a world-class product.

```mermaid
flowchart TB
  subgraph E1["2000s: Self-Hosted Era (~30+ Specialists)"]
    direction LR
    E1A("Own Servers and Ops") --- E1B("Custom Auth and Billing") --- E1C("Separate Frontend, Backend, QA")
  end

  subgraph E2["2010s: Cloud and APIs Era (~10-15 Specialists)"]
    direction LR
    E2A("Cloud Absorbs Infra") --- E2B("APIs Absorb Plumbing") --- E2C("Leaner Product Squads")
  end

  subgraph E3["2020s: AI-Native Era (~3-5 Generalists)"]
    direction LR
    E3A("AI Compresses Cross-Stack Work") --- E3B("Prototypes in Hours") --- E3C("Minimal Coordination Tax")
  end

  E1 ==>|"Cloud and OSS lower fixed costs"| E2
  E2 ==>|"AI collapses execution friction"| E3

  classDef era1 fill:#334155,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
  classDef era2 fill:#3730a3,stroke:#818cf8,stroke-width:1.5px,color:#ffffff
  classDef era3 fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff

  class E1A,E1B,E1C era1
  class E2A,E2B,E2C era2
  class E3A,E3B,E3C era3

  style E1 fill:transparent,stroke:#94a3b8,stroke-width:1.5px,stroke-dasharray:5 5
  style E2 fill:transparent,stroke:#818cf8,stroke-width:1.5px,stroke-dasharray:5 5
  style E3 fill:transparent,stroke:#2dd4bf,stroke-width:2px,stroke-dasharray:5 5
```

_Each infrastructure wave pushed specialized capabilities outside the team boundary, steadily shrinking the minimum viable team size._

## Incentives, Ownership, and Principal–Agent Drift

Coordination overhead explains why large teams move slowly. Incentive economics explains why they often optimize for the wrong things.

In a small team, attribution is unambiguous and feedback from customers is immediate. If the checkout flow breaks or feels clumsy, everyone feels it directly; nobody can hide behind a swimlane. The classic collective-action problem — free-riding on others' effort — is nearly impossible when every contributor's work is plainly visible on the surface of the product.

As headcount grows, the [principal–agent problem](https://en.wikipedia.org/wiki/Principal%E2%80%93agent_problem) creeps inside the engineering org. The gap widens between the real objective (building something customers love and rely on) and the legible internal proxies used to evaluate work (story points closed, design docs authored, services launched, headcount managed).

Worse, risk becomes asymmetric. In a large org, the downside of a bold bet that fails is often personal and visible, while the upside is diffused across layers of stakeholders. Rational actors respond by hedging: writing defensive specs, seeking broader consensus, and favoring incremental safety over decisive taste.

```mermaid
flowchart TB
  subgraph Small["Small Team: Direct Reality Loop"]
    direction LR
    S1("Small Team: Shared Context") --> S2("Ship Fast")
    S2 --> S3(["Live User Reality"])
    S3 ==>|"Direct Ownership and Signal"| S1
  end

  subgraph Large["Large Org: Layered Proxy Loop"]
    direction LR
    L1(["User Signal"]) --> L2("PRDs and Alignment")
    L2 --> L3("Handoffs and Reviews")
    L3 --> L4("Internal Proxy Metrics")
    L4 -.->|"Delayed and Distorted Signal"| L1
  end

  classDef good fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
  classDef reality fill:#1d4ed8,stroke:#60a5fa,stroke-width:2px,color:#ffffff
  classDef friction fill:#334155,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
  classDef drift fill:#991b1b,stroke:#f87171,stroke-width:2px,color:#ffffff

  class S1,S2 good
  class S3,L1 reality
  class L2,L3 friction
  class L4 drift

  style Small fill:transparent,stroke:#2dd4bf,stroke-width:2px,stroke-dasharray:5 5
  style Large fill:transparent,stroke:#f87171,stroke-width:1.5px,stroke-dasharray:5 5
```

_Small teams close the loop directly against user reality; large organizations add coordination layers where incentives gradually drift toward internal proxies._

Small teams avoid this drift because they remain **antifragile**. They stay close enough to reality to make small, fast, reversible bets — learning directly from user behavior instead of internal debate.

## How AI Rewrites the Equation

All three forces — coordination drag, specialist silos, and incentive drift — already favored small teams. AI has pushed that conviction even further, though not for the usual headline reason. Helping engineers write code faster is nice, but typing speed was rarely what held great products back.

AI matters because it alters three structural cost curves inside a team:

1. **It compresses the specialist boundary.** A high-agency generalist equipped with modern AI tools can credibly move across backend services, frontend interfaces, SQL analysis, infrastructure config, automated tests, and documentation without stalling in another team's backlog. Most handoffs do not disappear because people work harder; they disappear because the work stays inside one person's head.
2. **It pushes the Coasean boundary inward.** Huge categories of work that historically justified dedicated headcount — glue code, migrations, internal dashboards, regression harnesses, localized copy, first-pass prototypes — drop steeply in marginal execution cost. Meanwhile, the cost of human-to-human coordination stays stubbornly high. When execution gets cheap and coordination stays expensive, economic equilibrium dictates a **smaller** optimal team size.
3. **It collapses the debate-to-reality loop.** Previously, building a working prototype took a sprint, so teams invested weeks debating hypotheticals in slides and docs. When a functional prototype can be built and exercised in an afternoon, speculative arguments lose their reason to exist. Teams replace internal politics with empirical tests against real users.

```echarts
{
  "title": {
    "text": "How AI Shifts Optimal Team Size",
    "subtext": "Illustrative cost model: Execution friction + Human coordination overhead",
    "left": "center",
    "top": 4,
    "itemGap": 6
  },
  "tooltip": {
    "show": false
  },
  "legend": {
    "top": 56,
    "data": [
      "Pre-AI Total Friction",
      "AI-Era Total Friction",
      "Coordination Overhead (Unchanged)"
    ]
  },
  "grid": {
    "left": "6%",
    "right": "6%",
    "top": 98,
    "bottom": 48,
    "containLabel": true
  },
  "xAxis": {
    "type": "category",
    "name": "Team Size (n)",
    "nameLocation": "middle",
    "nameGap": 28,
    "data": ["2", "4", "6", "8", "10", "12", "14", "16", "18", "20"]
  },
  "yAxis": {
    "type": "value",
    "name": "Total Cost (Low → High)",
    "nameLocation": "middle",
    "nameGap": 24,
    "axisLine": {
      "show": true,
      "symbol": ["none", "arrow"],
      "symbolSize": [8, 10]
    },
    "axisTick": {
      "show": false
    },
    "axisLabel": {
      "show": false
    },
    "splitLine": {
      "lineStyle": {
        "type": "dashed",
        "opacity": 0.2
      }
    }
  },
  "series": [
    {
      "name": "Pre-AI Total Friction",
      "type": "line",
      "smooth": true,
      "symbol": "circle",
      "symbolSize": 6,
      "itemStyle": {
        "color": "#6366f1"
      },
      "lineStyle": {
        "width": 3,
        "color": "#6366f1"
      },
      "data": [138.0, 94.7, 76.3, 69.0, 68.3, 72.3, 79.9, 90.6, 104.0, 120.0],
      "markPoint": {
        "symbolSize": 48,
        "data": [
          { "name": "Pre-AI Optimum", "coord": ["10", 68.3], "value": "n=10" }
        ]
      },
      "markLine": {
        "silent": true,
        "symbol": ["none", "none"],
        "lineStyle": {
          "type": "dotted",
          "width": 2,
          "color": "#6366f1"
        },
        "data": [
          {
            "xAxis": "10",
            "label": { "formatter": "Pre-AI Optimum", "position": "insideEndTop" }
          }
        ]
      }
    },
    {
      "name": "AI-Era Total Friction",
      "type": "line",
      "smooth": true,
      "symbol": "circle",
      "symbolSize": 7,
      "itemStyle": {
        "color": "#10b981"
      },
      "lineStyle": {
        "width": 3.5,
        "color": "#10b981"
      },
      "areaStyle": {
        "color": "rgba(16, 185, 129, 0.10)"
      },
      "data": [23.0, 18.0, 18.8, 23.0, 30.0, 39.4, 51.1, 65.0, 81.0, 99.1],
      "markPoint": {
        "symbolSize": 48,
        "data": [
          { "name": "AI-Era Optimum", "coord": ["4", 18.0], "value": "n=4" }
        ]
      },
      "markLine": {
        "silent": true,
        "symbol": ["none", "none"],
        "lineStyle": {
          "type": "dotted",
          "width": 2,
          "color": "#10b981"
        },
        "data": [
          {
            "xAxis": "4",
            "label": { "formatter": "AI Optimum", "position": "insideEndTop" }
          }
        ]
      },
      "markArea": {
        "silent": true,
        "data": [
          [
            {
              "name": "Equilibrium Shifts Left",
              "xAxis": "4",
              "itemStyle": { "color": "rgba(16, 185, 129, 0.08)" },
              "label": { "position": "insideTop", "fontSize": 11 }
            },
            { "xAxis": "10" }
          ]
        ]
      }
    },
    {
      "name": "Coordination Overhead (Unchanged)",
      "type": "line",
      "smooth": true,
      "symbol": "none",
      "itemStyle": {
        "color": "#f59e0b"
      },
      "lineStyle": {
        "type": "dashed",
        "width": 2,
        "color": "#f59e0b"
      },
      "data": [0.5, 3.0, 7.5, 14.0, 22.5, 33.0, 45.5, 60.0, 76.5, 95.0]
    }
  ]
}
```

_Illustrative economic model: AI sharply lowers execution and specialization friction on the left side of the curve while human coordination overhead on the right remains unchanged, pulling the optimal team size to the left._

In short, AI does not merely raise the output of each engineer. It strips away the coordination tax that previously forced teams to grow before they could be ambitious.

## The New Bottleneck: Judgment and Verification

When execution becomes abundant, scarcity moves elsewhere. The binding constraints on a small, AI-leveraged team become **problem selection, architectural judgment, product taste, and rigorous verification**.

AI is a multiplier, not a substitute for discipline. A small team with muddled priorities and weak taste will simply produce incoherent features, bloated surfaces, and subtle bugs faster than before. In high-stakes domains — payments, risk, fraud, security, distributed reliability — writing the code was never the hardest part. Knowing what _must_ hold true under adversarial conditions, what edge cases will break at scale, and what _not_ to build at all matters more than ever.

```mermaid
flowchart TB
  subgraph Upstream["Upstream: Human Scarcity"]
    direction LR
    U1("Problem Selection") --- U2("Product Taste and Architecture")
  end

  subgraph Middle["Middle: AI-Compressed Execution"]
    direction LR
    M1("High-Agency Generalists") --> M2("AI-Amplified Code, Tests, and Prototypes")
  end

  subgraph Downstream["Downstream: Human Scarcity"]
    direction LR
    D1("Rigorous Verification") --- D2("Edge Cases, Risk, and Reliability")
  end

  R(["Live User Reality"])

  Upstream --> Middle
  Middle --> Downstream
  Downstream --> R
  R ==>|"Fast Empirical Feedback"| Upstream

  classDef upstream fill:#3730a3,stroke:#818cf8,stroke-width:2px,color:#ffffff
  classDef middle fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
  classDef downstream fill:#92400e,stroke:#fbbf24,stroke-width:2px,color:#ffffff
  classDef reality fill:#1d4ed8,stroke:#60a5fa,stroke-width:2px,color:#ffffff

  class U1,U2 upstream
  class M1,M2 middle
  class D1,D2 downstream
  class R reality

  style Upstream fill:transparent,stroke:#818cf8,stroke-width:2px,stroke-dasharray:5 5
  style Middle fill:transparent,stroke:#2dd4bf,stroke-width:2px,stroke-dasharray:5 5
  style Downstream fill:transparent,stroke:#fbbf24,stroke-width:2px,stroke-dasharray:5 5
```

_As AI compresses execution in the middle of the loop, leverage and scarcity concentrate upstream in problem selection and downstream in verification._

This also poses an uncomfortable challenge for engineering leadership. For decades, organizational prestige and career progression were tethered to headcount — managing larger teams was the standard proxy for larger impact. That incentive directly fights the new economics. The highest-leverage leaders going forward will design smaller, end-to-end accountable teams with clear problem ownership, minimal handoffs, and uncompromising standards for verification.

## Small by Design

For most of software history, staying small was a temporary constraint — something startups endured until funding allowed them to "scale the team." With AI, staying small shifts from a constraint into a durable structural advantage — which is why my conviction that small teams ship great products has only grown stronger.

Great products have always carried the unmistakable coherence of a few minds working in tight sync. The quadratic drag of coordination, the friction of specialized silos, and the quiet decay of principal–agent drift are all natural consequences of headcount. AI does not erase those laws of human organizations — it simply lets small teams refuse to pay them for far longer.

Ambition no longer requires an army. It requires a sharp problem, tight feedback loops, strong judgment, and a small team trusted to own the whole thing.
