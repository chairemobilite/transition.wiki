# Generalized Cost Functions for Public Transit
## A Comprehensive Parameter Guide for Network Optimization

**Document Purpose:** Wiki documentation and implementation guide for the Transition transit network optimization platform

**Scope:** Urban, regional, and intercity public transit modes

**Authorship** Anthropic AI Claude Opus 4.5, modified by Chaire Mobilite

**Last Updated:** January 2026

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Standard Functional Forms](#2-standard-functional-forms)
3. [In-Vehicle Time (IVT)](#3-in-vehicle-time-ivt)
4. [Waiting Time](#4-waiting-time)
5. [Walking Time](#5-walking-time)
6. [Differentiated Time Valuations](#6-differentiated-time-valuations)
7. [Transfer Penalties](#7-transfer-penalties)
8. [Transfer Penalties by Frequency Combination](#8-transfer-penalties-by-frequency-combination)
   - 8.1 [Timed Transfers and Integrated Timetables](#81-timed-transfers-and-integrated-timetables-taktfahrplan)
9. [Value of Time](#9-value-of-time)
10. [Crowding and Comfort](#10-crowding-and-comfort)
11. [Reliability](#11-reliability)
12. [Mode-Specific Constants](#12-mode-specific-constants)
13. [Regional Parameter Summary Tables](#13-regional-parameter-summary-tables)
14. [Implementation Recommendations for Transition](#14-implementation-recommendations-for-transition)
15. [References](#15-references)

---

## 1. Introduction

The generalized cost function represents the total perceived disutility a traveler experiences during a transit journey. It combines time components, monetary costs, and comfort/convenience factors into a single comparable metric, enabling route choice modeling, network optimization, and accessibility analysis.

### Why Generalized Cost Matters

Transit users make route choices based on their perception of the entire journey experience—not just travel time or fare in isolation. Research consistently shows that:

- **Out-of-vehicle time** (walking, waiting, transferring) is perceived as **1.5–2.5× more burdensome** than in-vehicle time
- **Transfers impose penalties** beyond the time they require, typically **5–18 equivalent minutes** per transfer
- **Crowding** can increase perceived travel time by **up to 2.5×** under severe conditions
- **Reliability** affects route choice independently of average travel time

Understanding these perceptions is essential for designing transit networks that travelers actually want to use.

### Applications

Generalized cost functions are used in:

- **Route choice models** (discrete choice / logit models)
- **Transit assignment** (distributing passengers across paths)
- **Accessibility analysis** (measuring destinations reachable within a given budget)
- **Network design optimization** (evaluating alternative network configurations)
- **Cost-benefit analysis** (monetizing user benefits of service improvements)

---

## 2. Standard Functional Forms

### Additive Formulation (Most Common)

The standard additive generalized cost function:

```
GC = Fare/VOT + IVT + α_walk × WalkTime + α_wait × WaitTime + τ × Transfers + β × f(Crowding)
```

Where:
- **GC** = Generalized cost (in equivalent minutes)
- **Fare** = Monetary cost of the trip
- **VOT** = Value of time ($/minute) — converts fare to time equivalent
- **IVT** = In-vehicle time (minutes)
- **α_walk** = Walking time multiplier (relative to IVT)
- **α_wait** = Waiting time multiplier (relative to IVT)
- **τ** = Transfer penalty (equivalent minutes per transfer)
- **β** = Crowding coefficient
- **f(Crowding)** = Function of passenger density or load factor

### Expanded Formulation

For more detailed modeling:

```
GC = Fare/VOT 
   + IVT × CrowdingMultiplier(load)
   + α_access × AccessWalkTime
   + α_egress × EgressWalkTime  
   + α_initial_wait × InitialWaitTime
   + Σ [ τ_pure + α_transfer_walk × TransferWalkTime + α_transfer_wait × TransferWaitTime ]
   + δ × ReliabilityPenalty
   + ASC_mode
```

### Multiplicative vs. Additive

Some formulations use multiplicative factors on IVT rather than additive penalties. These are mathematically equivalent when expressed relative to IVT but differ in how they scale with trip length.

**Additive example:** Transfer penalty = 10 minutes (constant regardless of trip length)

**Multiplicative example:** Transfer penalty = 0.2 × IVT (penalty increases with trip length)

Most research supports **additive transfer penalties** for the pure penalty component, with waiting and walking time at transfers treated separately.

### Detailed Variable Nomenclature

For flexible implementation, the following variables are recommended:

| Variable | Description | Detailed Section |
|----------|-------------|------------------|
| `T_access_orig` | Access time at origin | Section 6.2 |
| `T_access_dest` | Access time at destination (egress) | Section 6.2 |
| `T_walk_transfer` | Total walking time at all transfers | Sections 5, 7 |
| `T_walk_transfer_i` | Walking time at transfer i | Section 7 |
| `T_wait_transfer` | Total waiting time at all transfers | Sections 4, 7 |
| `T_wait_transfer_i` | Waiting time at transfer i | Sections 6.1, 8 |
| `T_ivt` | Total in-vehicle time | Section 3 |
| `T_ivt_j` | In-vehicle time by mode j | Section 3 |
| `N_transfers` | Total number of transfers | Section 7 |
| `N_transfers_xy` | Number of transfers from mode x to mode y | Section 8 |
| `N_transfers_freq_xy`| Number of transfers from freq x to freq y | Section 8 |
| `Transfer_k` | Indicator for transfer k | Section 7 |
| `Headway_L1` | Service headway of the first line boarded | Section 4 |
| `Crowding_seg` | On-board crowding by segment (v2) | Section 10 |
| `Is_timed_i` | Flag: is transfer i a timed/coordinated transfer | Section 8.1 |

#### Options for Modeling Individual Transfers

Two approaches are available:

**Option A - Aggregated:** Use total times across all transfers
```
T_walk_transfer = Σ T_walk_transfer_i
T_wait_transfer = Σ T_wait_transfer_i
```

**Option B - Disaggregated:** Model each transfer individually
```
Transfer_Cost = Σᵢ [ PTP(i) + α_walk × T_walk_transfer_i + α_wait × T_wait_transfer_i ]
```

Option B allows for transfer-specific adjustments (timed vs. untimed, good vs. poor facility).

---

## 3. In-Vehicle Time (IVT)

In-vehicle time serves as the **reference unit** against which other time components are measured. By convention, IVT has a coefficient of 1.0.

### Mode Variations

While IVT typically has a base coefficient of 1.0, perceived IVT varies by mode due to comfort differences:

| Mode | Relative IVT Weight | Notes |
|------|-------------------|-------|
| Metro/Subway | 1.00 (reference) | Smooth ride, predictable |
| Light Rail/Tram | 1.00–1.05 | Similar to metro |
| Urban Bus | 1.05–1.15 | More variable, stop-start |
| Regional Rail | 0.90–1.00 | Comfortable, productive time |
| Intercity Rail | 0.85–0.95 | Most comfortable, workspace |

These variations are often captured through **Alternative Specific Constants (ASCs)** rather than explicit IVT multipliers.

### Crowding Adjustment

IVT is typically multiplied by a crowding factor when passengers must stand or experience high density. See Section 9 for details.

---

## 4. Waiting Time

### Key Insight

Waiting time multipliers show remarkable consistency across contexts: **1.5–2.5× IVT** is the standard range worldwide.

### Summary Table by Region

| Region/Source | Waiting Time Multiplier | Year | Methodology |
|---------------|------------------------|------|-------------|
| UK WebTAG | 2.5× | 2017 | SP synthesis |
| France CGSP | 1.5× | 2013 | National study |
| European Meta-Analysis (Urban) | 1.50× | 2016 | RP meta-analysis |
| European Meta-Analysis (Inter-urban) | 1.76× | 2016 | RP meta-analysis |
| Australia ATAP | 2.0× | 2025 | Guidelines |
| Netherlands | 1.5–1.6× | 2018 | RP study |
| US Practice | 2.0× (typical) | Various | Planning models |
| London (post-pandemic) | 1.92–1.94× | 2022 | RP study |

### Frequency-Based vs. Schedule-Based Waiting

The **0.5 × Headway** rule assumes random passenger arrivals and applies to **frequent services** (headways ≤ 10–12 minutes).

For **infrequent services** (headways > 10–12 minutes):
- Passengers consult schedules and time their arrivals
- Expected wait ≈ **0.25 × Headway + buffer** (typically 3–5 minutes)
- Some studies suggest using **schedule delay** rather than waiting time

| Headway | Passenger Behavior | Expected Wait Formula |
|---------|-------------------|----------------------|
| ≤ 10 min | Random arrival | 0.5 × Headway |
| 10–20 min | Mixed behavior | 0.3–0.4 × Headway |
| > 20 min | Schedule-coordinated | 0.25 × Headway + safety buffer |

### Transfer Waiting vs. Initial Waiting

Some studies find **transfer waiting** is perceived differently from **initial waiting**:

- Transfer waiting often carries additional anxiety (fear of missing connection)
- Quality of transfer environment matters significantly
- Real-time information can reduce transfer wait disutility

---

## 5. Walking Time

### Summary Table

| Region/Source | Walking Time Multiplier | Notes |
|---------------|------------------------|-------|
| UK WebTAG | 2.0× | All walking |
| France CGSP | 2.0× | Guidelines |
| European Meta-Analysis (Urban) | 1.45× | RP studies |
| European Meta-Analysis (Inter-urban) | 1.70× | RP studies |
| Australia ATAP | 1.5× | Guidelines |
| US Practice | 2.0× | Traditional |

### Access/Egress vs. Transfer Walking

Walking components may be valued differently:

| Walking Type | Typical Multiplier | Notes |
|--------------|-------------------|-------|
| Access (home to stop) | 1.5–2.0× | Often more acceptable |
| Egress (stop to destination) | 1.5–2.0× | Similar to access |
| Transfer walking | 1.7–2.5× | Higher burden perception |
| Walking with luggage | 2.5–3.0× | Additional discomfort |

### Environmental Factors

Walking multipliers should be adjusted for:
- **Grade/slope:** +50–100% for significant hills
- **Shelter availability:** Premium for exposed walking
- **Safety/lighting:** Particularly important for evening/night
- **Weather protection:** Indoor connections valued

---

## 6. Differentiated Time Valuations

### Overview

Research consistently shows that the **location within a journey** significantly affects how time is perceived. This section addresses two key distinctions:

1. **Initial waiting time vs. transfer waiting time**
2. **Access walking vs. egress walking vs. transfer walking**

Understanding these differences enables more accurate route choice modeling and better-targeted network improvements.

### 6.1 Initial Waiting Time vs. Transfer Waiting Time

#### Key Research Findings

The distinction between initial waiting (at the origin stop) and transfer waiting (between vehicles) has been studied in several contexts, with mixed findings:

**Ansari Esfeh et al. ([2020](#ref-ansari2020), [2021](#ref-ansari2021))** developed comprehensive waiting time formulations distinguishing three locations: origin, transfer points, and destination. They note that many transit studies only consider waiting time at the origin, overlooking waiting at transfer points and destination (for passengers with fixed arrival times). Their key insight is that passenger behavior (planning vs. non-planning) differs across these locations.

**Austin, Texas study (ITM 2014):** Found the initial waiting time has a normalized weight of **2.84× IVT**, while transfer waiting showed a positive coefficient (1.77× relative to IVT). This counterintuitive finding suggests passengers prefer safer transfers with slightly longer wait times over tight connections with high missed-connection risk.

**San Francisco (SFCTA CHAMP model):** Uses identical multipliers of **2.0×** for both initial and transfer wait time, treating them as equivalent in disutility.

**Metropolitan Transportation Commission (MTC):** Similarly applies **2.0×** multipliers to both initial wait time and transfer wait time.

#### Theoretical Considerations

| Waiting Type | Multiplier Range | Key Factors |
|--------------|-----------------|-------------|
| Initial wait | 1.5–2.5× IVT | - Predictable (known departure) |
|  |  | - Control over arrival time |
|  |  | - Familiar environment |
| Transfer wait | 2.0–3.0× IVT | - Anxiety about missed connection |
|  |  | - Dependence on first leg's reliability |
|  |  | - Unfamiliar environment |
|  |  | - Real-time info availability |

**Key insight from Guo & Wilson ([2011](#ref-guo2011)):** Transfer waiting disutility depends heavily on the **transfer environment** (shelter, seating, real-time information, wayfinding) rather than just the duration. Poor transfer facilities amplify the perceived burden.

#### Planning vs. Non-Planning Passengers

Ansari Esfeh et al. ([2020](#ref-ansari2020)) introduce an important distinction:

- **Non-planning passengers:** Arrive randomly at stops; experience full expected wait (0.5 × headway for uniform arrivals)
- **Planning passengers:** Consult schedules; experience minimal wait but incur **planning costs**

This distinction applies differently at each journey stage:

| Stage | Non-Planning Behavior | Planning Behavior |
|-------|----------------------|-------------------|
| Origin (initial) | Random arrival; full wait | Timed arrival; minimal wait |
| Transfer | Determined by connection timing | May adjust behavior based on real-time info |
| Destination | N/A for most passengers | Some have fixed arrival time constraints |

#### Recommended Approach

For practical implementation:

```yaml
waiting_time_multipliers:
  initial_wait: 2.0    # Reference value
  transfer_wait: 2.2   # Slightly higher due to anxiety
  transfer_wait_with_RTI: 1.8   # Real-time info reduces uncertainty
  transfer_wait_poor_facility: 2.5   # Exposed, poor environment
```

### 6.2 Access Walking vs. Egress Walking vs. Transfer Walking

#### Key Research Findings

**Wardman meta-analyses ([2001](#ref-wardman2001), [2004](#ref-wardman2004), [2011](#ref-abrantes2011)):** The most comprehensive UK evidence, covering 226 studies and 1,749 valuations, found walking time valued at approximately **1.65× IVT** (63 studies), but noted significant variation based on:
- Mode context
- Journey purpose
- Distance
- Survey methodology (SP vs. RP)

Wardman ([2001](#ref-wardman2001)) found urban metro-metro transfers valued walking at about **half** the onerousness of interurban values, while interurban studies valued walking at almost **twice** IVT.

**Amsterdam route choice study (Yap et al., [2022a](#ref-yap2022a)):** Estimated mode-specific in-vehicle and waiting times, plus transfer time, finding that transfer attributes have distinct valuations from access/egress attributes.

**Hoogendoorn-Lanser et al. ([2005](#ref-hoogendoorn2005), [2006](#ref-hoogendoorn2006)):** Studied multimodal route choice in the Rotterdam-Dordrecht region, explicitly distinguishing:
- Access leg choices
- Egress leg choices  
- Transfer walking within the main mode

Their hierarchical nested logit models found significant differences in preferences between **home-end** (access) and **activity-end** (egress) trip characteristics.

**Paris region transfer study (MDPI, [2022](#ref-paris2022)):** Estimated transfer time using 2018 Household Travel Survey data, distinguishing:
- Walk access time
- Wait time to board first transit mode
- In-vehicle time
- Transfer time (for multi-leg trips)
- Walk egress time

#### Summary of Differentiated Walking Valuations

| Walking Type | Typical Multiplier | Evidence Sources |
|--------------|-------------------|------------------|
| Access walk | 1.5–2.0× IVT | Wardman meta-analysis; planning practice |
| Egress walk | 1.5–2.0× IVT | Similar to access; slightly less studied |
| Transfer walk | 1.7–2.5× IVT | Higher due to environment, wayfinding |
| Transfer walk (poor facility) | 2.5–3.0× IVT | Guo & Wilson (2011); outdoor/complex |
| Transfer walk (good facility) | 1.5–2.0× IVT | Cross-platform; enclosed; escalators |

**Guo & Wilson ([2011](#ref-guo2011))** specifically decomposed transfer cost into three components with distinct policy implications:
1. **Transfer walking** → Addressed by physical design (escalators, moving walkways)
2. **Transfer waiting** → Addressed by service coordination, frequency
3. **Transfer penalty (pure)** → Addressed by information, environment quality

#### Why Transfer Walking is Valued Higher

Several factors explain why transfer walking typically has a higher multiplier:

1. **Unfamiliar environment:** Unlike the home neighborhood (access walk), transfer environments may be complex or poorly signed
2. **Time pressure:** Passengers may rush to make connections, increasing stress
3. **Wayfinding burden:** Cognitive load of navigating stations/stops
4. **Level changes:** Stairs, escalators, elevators add effort
5. **Luggage/encumbrance:** Carrying bags through stations
6. **Exposure to elements:** Many transfers require outdoor walking

#### Home-End vs. Activity-End Asymmetry

Hoogendoorn-Lanser's research identified a potential asymmetry:

- **Home-end (access):** Passengers have more control, familiarity, and can adjust departure time
- **Activity-end (egress):** Less familiar; may be more time-pressured; uncertain about exact routing

This suggests potentially different valuations, though empirical evidence is limited. The asymmetry may be more pronounced for **non-commuting trips** where the destination is unfamiliar.

#### Practical Implementation

**San Francisco TFResource Practice:**

| Component | SFCTA (CHAMP) | MTC (Travel Model One) |
|-----------|---------------|------------------------|
| Walk access | ~0.5–2.0× (varies by quality) | 2.0× |
| Walk egress | ~0.5–2.0× (varies by quality) | 2.0× |
| Walk transfer | 2.0× | 2.0× |
| Drive access | 1.0× | — |
| Drive egress | 1.0× | — |

SFCTA notably uses **walk quality** (based on slope, indirectness, road capacity, density) to adjust walk access/egress multipliers between 0.5× and 2.0×.

#### Recommended Configuration by Claude AI Opus 4.5

```yaml
walking_time_multipliers:
  access_walk:
    base: 1.8
    adjustments:
      steep_grade: +0.5      # Add to base
      poor_sidewalk: +0.3
      good_environment: -0.3  # Subtract from base
  
  egress_walk:
    base: 1.8
    adjustments:
      unfamiliar_area: +0.2
      good_wayfinding: -0.2
  
  transfer_walk:
    base: 2.0
    adjustments:
      cross_platform: -0.5    # Same platform
      enclosed_connection: -0.2
      outdoor_unsheltered: +0.5
      complex_wayfinding: +0.3
      escalator_available: -0.1
```

### 6.3 Combined Framework for Implementation by Claude AI Opus 4.5

The fully differentiated generalized cost function:

```python
def calculate_generalized_cost_differentiated(
    ivt: float,
    access_walk: float,
    egress_walk: float,
    initial_wait: float,
    transfers: list[TransferInfo],
    fare: float,
    config: DifferentiatedCostConfig
) -> float:
    
    gc = fare / (config.vot_per_hour / 60)
    gc += ivt  # Reference unit
    
    # Differentiated walking
    gc += config.access_walk_mult * access_walk
    gc += config.egress_walk_mult * egress_walk
    
    # Initial waiting (may differ from transfer)
    gc += config.initial_wait_mult * initial_wait
    
    # Each transfer treated separately
    for transfer in transfers:
        gc += config.transfer_walk_mult * transfer.walk_time
        
        # Transfer waiting may depend on environment
        wait_mult = config.transfer_wait_mult
        if transfer.has_real_time_info:
            wait_mult *= 0.9  # 10% reduction
        if not transfer.is_sheltered:
            wait_mult *= 1.15  # 15% increase
        
        gc += wait_mult * transfer.wait_time
        gc += transfer.pure_penalty
    
    return gc
```

---

## 7. Transfer Penalties

### The Pure Transfer Penalty (PTP)

The **pure transfer penalty** represents the disutility of making a transfer **beyond** the walking and waiting time it requires. It captures:

- Psychological disruption of trip continuity
- Anxiety about missing connections
- Discomfort of leaving one vehicle and boarding another
- Information burden and wayfinding

### Summary of PTP Values from Literature

| Study/Location | Mode Pair | PTP (IVT-equiv minutes) | Year |
|----------------|-----------|------------------------|------|
| Madrid Metro | Metro-Metro (1 transfer) | 15.2–17.7 | 2018 |
| Madrid Metro | 2nd transfer | +22% additional | 2018 |
| Netherlands | Urban bus/tram | 5.0 | 2018 |
| Boston (MBTA) | Rail | 12–15 | 2004 |
| Edinburgh | Bus-Bus | 4.5 | Various |
| Edinburgh | Rail-Rail | 8.0 | Various |
| Stockholm | Subway-Subway | 4.4 | Various |
| Stockholm | Bus-Bus | 49.5 | Various |
| Sydney (TfNSW) | Bus-to-bus | 14.8 | Recent |
| SNCF France (Intercity) | Rail | 90 (1.5 hours) | Wikipedia |
| Cross-platform transfers | Various | ~0–3 | Minimal |

### Transfer Penalty by Transfer Quality

| Transfer Quality | PTP (minutes) | Characteristics |
|-----------------|---------------|-----------------|
| Cross-platform (timed) | 0–3 | Same platform, coordinated |
| Same station (short walk) | 5–10 | Protected environment |
| Street transfer (good) | 10–15 | Short walk, visible stop |
| Street transfer (poor) | 15–25 | Longer walk, poor wayfinding |
| Modal interchange (good) | 8–12 | Well-designed terminal |
| Modal interchange (poor) | 15–30+ | Complex, exposed |

### Multiple Transfers

Transfer penalties are **not strictly additive**. Some formulations use:

- **Progressive penalties:** 1st transfer = τ₁, 2nd transfer = τ₂ > τ₁
- **San Francisco MTC model:** 5/10/30 minutes for 1st/2nd/3rd transfers
- **Maximum transfer limits:** Many models cap at 2–3 transfers

### Total Transfer Cost Formula

```
Transfer_Cost = PTP + α_walk × Transfer_Walk + α_wait × Transfer_Wait
```

For multiple transfers:
```
Total_Transfer_Cost = Σᵢ [ PTP(i) + α_walk × Walk(i) + α_wait × Wait(i) ]
```

---

## 8. Transfer Penalties by Frequency Combination

### Research Gap

**Important finding:** Despite extensive searching across English, French, German, Dutch, and Spanish sources, **no specific academic research was found** that directly quantifies transfer penalties for the four frequency combinations:

1. Frequent line → Frequent line
2. Frequent line → Infrequent line
3. Infrequent line → Frequent line
4. Infrequent line → Infrequent line

This represents a **significant gap in the literature** that may warrant original research. Typically, in urban context, frequent line is <= 10 min, in regional up to 15 min and for long-distance/intercity: up to 30 min as the threshold.

### Theoretical Framework

Based on related research, we can develop a theoretical framework:

#### Components of Frequency-Dependent Transfer Disutility

1. **Waiting time at transfer** depends on the **destination line's headway**
2. **Anxiety/uncertainty** increases when **destination line is infrequent**
3. **Missed connection risk** depends on both lines' reliability
4. **Schedule coordination** is more critical for infrequent services

#### Proposed Model

Total transfer disutility by frequency combination:

```
Transfer_Disutility(origin_freq, dest_freq) = 
    PTP_base 
    + α_wait × Expected_Wait(dest_headway)
    + Anxiety_Factor(dest_freq)
    + Coordination_Bonus(if_timed_transfer)
```

Where:
- **Expected_Wait(dest_headway)** depends on whether destination is frequent or schedule-based
- **Anxiety_Factor** increases for infrequent destination services

#### Proposed Parameter Values

Based on synthesis of related research and theoretical reasoning:

| Transfer Type | PTP (min) | Expected Wait | Anxiety Factor | Total (approx) |
|--------------|-----------|---------------|----------------|----------------|
| Frequent → Frequent | 5–8 | 0.5 × H_dest (2–5 min) | Low (+0–2 min) | **7–15 min** |
| Frequent → Infrequent | 8–12 | 0.25 × H_dest + buffer (5–15 min) | High (+5–10 min) | **18–37 min** |
| Infrequent → Frequent | 5–8 | 0.5 × H_dest (2–5 min) | Low (+0–2 min) | **7–15 min** |
| Infrequent → Infrequent | 8–12 | Depends on schedule coordination | Very High (+10–15 min) | **20–40+ min** |

**Key insight from Human Transit blog:** *"I would think nothing of transferring from a north-south 20-minute-headway route to an east-west 4-minute-headway route, but might consider the reverse more carefully."* This confirms asymmetric perception based on destination line frequency.

#### Frequency Thresholds

| Classification | Headway | Typical Settings |
|---------------|---------|------------------|
| High frequency | ≤ 10 min | Dense urban metro, BRT, frequent bus |
| Medium frequency | 10–20 min | Most urban bus routes |
| Low frequency | 20–30 min | Suburban routes |
| Very low frequency | > 30 min | Rural, some regional |

#### Timed Transfers

When transfers are **coordinated/timed**:
- Waiting time penalty → near zero (holding for connection)
- Anxiety factor → reduced
- PTP base → remains (still a disruption)

```
Timed_Transfer_Cost ≈ PTP_base + α_walk × Transfer_Walk + minimal_wait
```

Research from German "Integrale Taktfahrplan" (integrated timetable) systems shows timed transfers can reduce total transfer penalty by 60–80%.

#### Link with Integrated Timetables (Integraler Taktfahrplan)

Research on Swiss and German integrated timetable systems shows that timed transfers can reduce total transfer penalty by **60–80%**.

| Parameter | Without Coordination | With Coordination | Reduction |
|-----------|---------------------|-------------------|-----------|
| Waiting time | H/2 (e.g., 30 min) | 3-8 min | 73-90% |
| Anxiety/uncertainty | High (+5-10 min) | Low (+0-2 min) | 80% |
| PTP base | 10-12 min | 6-8 min | 33% |
| **Total** | 45-52 min | 9-18 min | **65-80%** |

The "symmetry principle" used in European integrated timetables requires route travel times to be designed as multiples of H/2 minus buffer time. Optimal route durations for hourly service are approximately 28, 58, or 88 minutes.

See also: [Documentation - Timed-Transfer Systems](Documentation-%E2%80%90-Timed%E2%80%90Transfer-Systems)

### Implementation Recommendation for Transition

For initial implementation, Claude AI Opus 4.5 recommends a **destination-frequency-dependent model**:

```python
def transfer_penalty(origin_headway, dest_headway, transfer_walk, is_timed=False):
    # Base PTP depends on destination frequency
    if dest_headway <= 10:
        ptp_base = 6  # minutes
        anxiety = 1   # minutes
    elif dest_headway <= 20:
        ptp_base = 8
        anxiety = 4
    else:
        ptp_base = 10
        anxiety = 8
    
    # Waiting time at transfer
    if dest_headway <= 12:
        # Frequent: random arrival
        expected_wait = 0.5 * dest_headway
    else:
        # Infrequent: schedule-coordinated
        expected_wait = 0.25 * dest_headway + 3  # +3 min buffer
    
    # Apply timed transfer reduction
    if is_timed:
        expected_wait = 2  # minimal
        anxiety = 0
    
    # Total penalty
    total = ptp_base + (2.0 * expected_wait) + (1.8 * transfer_walk) + anxiety
    
    return total
```

### 8.1 Timed Transfers and Integrated Timetables (Taktfahrplan)

#### Definition

Timed transfers (pulse scheduling / coordinated transfers) are systems where vehicles from multiple routes are scheduled to arrive simultaneously at transfer points, minimizing passenger waiting time. Combined with clockface timetables (Taktfahrplan), where departures occur at consistent intervals (e.g., :15, :45 every hour), these systems create integrated networks that are both memorable and efficient.

#### Impact on the Generalized Cost Function

**Without coordination:** Average transfer wait = H/2 (30 min for hourly service)

**With coordination:** Average transfer wait = Buffer/2 (typically 3-8 min)

Documented reductions:
- Transfer waiting time: **-60% to -85%**
- Pure transfer penalty: **-10% to -30%** (reduced anxiety)
- Reliability penalty: **-20% to -50%**
- Connection probability: Improved to **95-98%**

For hourly services, this translates to **22-27 equivalent minutes saved per transfer**.

#### Expected Wait Time Formula with Coordination

```python
from scipy.stats import norm
from math import sqrt

def timed_transfer_expected_wait(
    buffer: float,           # Planned buffer time (min)
    sigma_feeder: float,     # Std dev of feeder vehicle arrival
    sigma_connecting: float, # Std dev of connecting vehicle departure
    headway: float           # Headway if connection is missed
) -> float:
    """
    Calculate expected wait time at a timed transfer point,
    accounting for the probability of missing the connection.
    """
    sigma_combined = sqrt(sigma_feeder**2 + sigma_connecting**2)
    prob_missed = 1 - norm.cdf(buffer / sigma_combined)

    wait_if_made = buffer / 2
    wait_if_missed = buffer + headway / 2

    return (1 - prob_missed) * wait_if_made + prob_missed * wait_if_missed
```

#### Buffer Time Recommendation

**Optimal buffer = 1.5 to 2.0 × σ_combined** (typically 2-6 minutes)

| System Reliability | σ_combined | Recommended Buffer | Connection Probability |
|--------------------|------------|-------------------|----------------------|
| High (Swiss rail) | 1-2 min | 3-4 min | 97-99% |
| Medium (urban bus) | 2-3 min | 4-6 min | 93-97% |
| Low (mixed traffic) | 3-5 min | 5-8 min | 85-93% |

#### Worldwide Examples

| Country | System | Implementation | Key Features |
|---------|--------|----------------|--------------|
| Switzerland | Integrated Taktfahrplan | Since 1982 | 98% connection reliability, all modes coordinated |
| Germany | Deutschlandtakt | In development (target 2070) | €50-60B investment, 30-min intercity pulse |
| Netherlands | Multi-hub integration | Since 1970 | Every station ≥2×/hour since 2014 |
| USA | Timed transfer (bus) | Various cities | Portland (1979), Ann Arbor, Boulder |

#### Implementation Flag for Transition

When a transfer is identified as **timed/coordinated**, apply the following adjustments:

```python
def transfer_penalty_with_coordination(
    base_penalty: float,
    transfer_walk: float,
    dest_headway: float,
    is_timed: bool = False,
    buffer: float = 4.0
) -> float:

    if is_timed:
        # Timed transfer: minimal wait, reduced anxiety
        expected_wait = buffer / 2  # ~2 min instead of H/2
        anxiety_factor = 0  # Eliminated
        ptp_reduction = 0.7  # 30% reduction in pure penalty
    else:
        # Standard transfer
        if dest_headway <= 12:
            expected_wait = 0.5 * dest_headway
        else:
            expected_wait = 0.25 * dest_headway + 3
        anxiety_factor = 4 if dest_headway <= 20 else 8
        ptp_reduction = 1.0

    ptp_base = 8 * ptp_reduction
    total = ptp_base + (2.0 * expected_wait) + (1.8 * transfer_walk) + anxiety_factor

    return total
```

See also: [Documentation - Timed-Transfer Systems](Documentation-%E2%80%90-Timed%E2%80%90Transfer-Systems)

---

## 9. Value of Time

### Purpose

Value of Time (VOT) converts monetary costs (fares) into time equivalents, enabling comparison of alternatives with different fare structures.

### Summary by Country

| Country | Business ($/hr) | Commuting ($/hr) | Leisure ($/hr) | Year |
|---------|----------------|------------------|----------------|------|
| USA (USDOT) | $25.40 | ~$14.10 (all purposes) | $13.60 | 2016 |
| France (Urban) | €17.50 | €10.00 | €6.80 | 2013 |
| France (Île-de-France) | €22.30 | €12.60 | €8.70 | 2013 |
| France (Rail) | €25.40 | — | — | 2013 |
| UK | £25.47 | Variable | Variable | 2017 |
| Australia | ~A$19 (40% avg wage) | Similar | Lower | 2025 |
| New Zealand | — | NZ$8.16 (seated) | NZ$6.61 | 2024 |
| Netherlands | €9.25 (all modes) | — | — | 2022 |

### Relationship to Wages

The common rule is:
- **Business travel:** VOT ≈ **100% of wage rate** (employer's time)
- **Commuting:** VOT ≈ **50–70% of wage rate**
- **Leisure:** VOT ≈ **35–50% of wage rate**

### Income Elasticity

VOT increases with income, with elasticity of approximately **0.7–0.9** with respect to GDP or average wages. Values should be updated periodically.

### Recommended Default for Transition

For North American applications: **$15–18 CAD/hour** (approximately 50% of median wage)

For fare-to-time conversion: `Fare_time_equivalent = Fare / (VOT / 60)`

---

## 10. Crowding and Comfort

### Crowding Multipliers

Crowding increases perceived in-vehicle time, especially when standing.

#### Summary of Values

| Source | Condition | Multiplier | Method |
|--------|-----------|------------|--------|
| UK Meta-Analysis | Seated (crowded) | 1.19× | Mixed |
| UK Meta-Analysis | Standing (average) | 2.32× | Mixed |
| Hong Kong MTR | Standing base | 1.265× | RP |
| Hong Kong MTR | Per passenger/m² | +0.119× | RP |
| Singapore MRT | Standing base | 1.18–1.24× | RP |
| Singapore MRT | Per passenger/m² | +0.18× | RP |
| Netherlands | Standing base | 1.16× | RP |
| Netherlands | Per passenger/m² | +0.06× | RP |
| London (post-COVID) | Standing | 1.42+× | RP |
| Paris Metro (SP) | At 125% load | 1.27× | SP |

#### French CGSP Formulas

```
Seated (with standees present): K = 1.00 + 0.08 × p
Standing: K = 1.25 + 0.09 × p
```

Where p = standing passengers per m²

#### Load Factor-Based Approximation

For practical implementation:

| Load Factor | Seated Multiplier | Standing Multiplier |
|-------------|-------------------|---------------------|
| ≤75% | 1.00 | N/A |
| 100% | 1.05–1.10 | N/A |
| 125% | 1.15–1.20 | 1.25–1.35 |
| 150% | 1.25–1.35 | 1.40–1.55 |
| 200% | 1.35–1.50 | 1.55–1.80 |
| 250%+ | 1.45–1.65 | 1.80–2.50 |

### Other Comfort Factors

Beyond crowding, comfort factors include:
- **Seat availability probability**
- **Climate control** (heating/AC)
- **Wi-Fi/workspace availability** (especially intercity)
- **Ride smoothness** (rail vs. bus)

These are typically captured in ASCs rather than explicit multipliers.

---

## 11. Reliability

### Reliability Ratio

The **Reliability Ratio (RR)** expresses the value of reducing travel time variability relative to reducing average travel time:

```
RR = Value of Reliability / Value of Travel Time
```

### Summary of Values

| Context | RR | Source |
|---------|-----|--------|
| Local public transport (NL) | 0.65 | 2022 |
| Rail commuters | 0.4–0.8 | Various |
| Car (business) | 0.21 | Netherlands |
| General range | 0.2–2.0 | Meta-analyses |

### Schedule Delay

Schedule delay distinguishes early vs. late arrival:

| Component | Weight (relative to VoTT) |
|-----------|---------------------------|
| Schedule Delay Early (SDE) | 0.5–0.8× |
| Schedule Delay Late (SDL) | 1.5–3.0× |
| Late arrival penalty (fixed) | Variable (context-dependent) |

The asymmetry reflects that **late arrival carries greater consequences** than early arrival for most trip purposes.

### Buffer Time Index

```
Buffer Index = (95th percentile travel time − Average travel time) / Average travel time
```

A buffer index of 40% for a 20-minute average trip means travelers must budget **28 minutes** to ensure 95% on-time arrival.

---

## 12. Mode-Specific Constants

### Alternative Specific Constants (ASCs)

ASCs capture **unmeasured mode attributes** that affect choice beyond the explicit time/cost variables:
- Comfort and prestige
- Habit and familiarity
- Perceived safety
- Environmental conditions

### Important Characteristics

- ASCs **cannot be transferred** across contexts—they must be calibrated locally
- ASCs are typically **relative to a reference mode** (often private car)
- Positive ASC = mode is preferred beyond its measured attributes
- Negative ASC = mode is dispreferred

### Typical Patterns

| Mode | Typical ASC Sign | Notes |
|------|------------------|-------|
| Metro/Rail | Positive to neutral | Often preferred over bus |
| Light Rail | Positive | "Rail premium" |
| Bus (standard) | Negative | Reference or below |
| Bus (BRT/premium) | Less negative to neutral | Better image |
| Private car | Often reference (0) | Or positive |

---

## 13. Regional Parameter Summary Tables

### North America (Recommended Defaults)

| Parameter | Recommended Value | Plausible Range |
|-----------|------------------|-----------------|
| Waiting time multiplier | 2.0× IVT | 1.75–2.5× |
| Walking time multiplier | 2.0× IVT | 1.5–2.5× |
| Transfer penalty (bus-bus) | 15 minutes | 10–20 |
| Transfer penalty (rail-rail) | 10 minutes | 5–15 |
| Transfer penalty (bus-rail) | 12 minutes | 8–18 |
| Value of time | $15–18 CAD/hour | Regional adjustment |
| Crowding (standing) | 1.5× seated IVT | 1.3–2.0× |

### Europe (Wardman Meta-Analysis Based)

| Parameter | Recommended Value | Notes |
|-----------|------------------|-------|
| Waiting time multiplier | 1.5× IVT | UK uses 2.5× |
| Walking time multiplier | 1.5× IVT (urban) | 1.7× inter-urban |
| Transfer penalty | 10–15 minutes | Context-dependent |
| Crowding (seated, p standees/m²) | 1.0 + 0.08p | French formula |
| Crowding (standing, p/m²) | 1.25 + 0.09p | French formula |

### Asia-Pacific (High-Density Urban)

Based on Hong Kong, Singapore, Tokyo RP studies:

| Parameter | Recommended Value | Source |
|-----------|------------------|--------|
| Standing base multiplier | 1.25× | HK/SG RP studies |
| Crowding increment | +0.15× per pax/m² | RP average |
| Waiting time multiplier | 1.5–2.0× | ATAP |
| Walking time multiplier | 1.5× | ATAP |

---

## 14. Implementation Recommendations for Transition

### Modular Cost Function

Implement a flexible, configurable generalized cost function (recommended by Claude AI Opus 4.5):

```python
class GeneralizedCostConfig:
    # Time multipliers (relative to IVT)
    wait_multiplier: float = 2.0
    walk_multiplier: float = 2.0
    
    # Transfer parameters
    transfer_penalty_same_mode: float = 8.0  # minutes
    transfer_penalty_cross_mode: float = 12.0
    transfer_penalty_poor_facility: float = 15.0
    
    # Frequency-based adjustments
    freq_threshold_high: int = 10  # minutes
    freq_threshold_medium: int = 20
    
    # Value of time
    vot_per_hour: float = 16.0  # $/hour
    
    # Crowding
    crowding_standing_base: float = 1.25
    crowding_increment_per_pax_m2: float = 0.15

def calculate_generalized_cost(
    ivt: float,
    access_walk: float,
    egress_walk: float,
    initial_wait: float,
    transfers: list[TransferInfo],
    fare: float,
    crowding_factor: float,
    config: GeneralizedCostConfig
) -> float:
    
    gc = fare / (config.vot_per_hour / 60)  # Fare to minutes
    gc += ivt * crowding_factor
    gc += config.walk_multiplier * (access_walk + egress_walk)
    gc += config.wait_multiplier * initial_wait
    
    for transfer in transfers:
        gc += calculate_transfer_cost(transfer, config)
    
    return gc
```

### Key Implementation Decisions

1. **Headway-based vs. schedule-based waiting:**
   - Use `0.5 × headway` for services ≤ 10 min
   - Use `0.25 × headway + 3` for services > 20 min
   - Interpolate for intermediate headways

2. **Crowding integration:**
   - For assignment: use iterative feedback
   - For accessibility: use average peak crowding estimates

3. **Transfer penalties:**
   - Implement mode-pair-specific penalties
   - Consider destination frequency for wait component
   - Allow timed transfer flag to reduce penalty

4. **Sensitivity testing:**
   - Test designs against ±20% parameter variations
   - Prioritize robust designs

5. **Local calibration:**
   - Calibrate ASCs to match observed mode shares
   - Adjust multipliers only within empirically-supported ranges

### Parameter Configuration File Format recommended by Claude AI Opus 4.5

```yaml
generalized_cost:
  # Reference: IVT = 1.0
  multipliers:
    walk_access: 2.0
    walk_egress: 2.0
    walk_transfer: 2.2
    wait_initial: 2.0
    wait_transfer: 2.2
  
  transfer_penalties:
    base:
      bus_to_bus: 12
      rail_to_rail: 8
      bus_to_rail: 10
      rail_to_bus: 12
    frequency_adjustment:
      to_infrequent_add: 5  # minutes added if dest headway > 15
    quality_adjustment:
      cross_platform: -5
      outdoor_unsheltered: +5
  
  value_of_time:
    default_per_hour: 16.0
    currency: CAD
  
  crowding:
    method: load_factor  # or 'density'
    seated_base: 1.0
    standing_base: 1.3
    increment_per_10pct_over_capacity: 0.05

  # Timed transfers / coordinated transfers configuration
  timed_transfers:
    enabled: true
    default_buffer: 4  # minutes
    anxiety_reduction: 0.8  # 80% reduction when timed
    wait_reduction: 0.75  # 75% reduction when timed
    ptp_reduction: 0.7  # 30% reduction in pure transfer penalty

    # Identification of coordinated transfer hubs
    coordinated_hubs:
      - name: "Central Station"
        lines: ["L1", "L2", "L3"]
        pulse_minute: 0  # Arrivals at :57-:59, departures at :01-:03
        buffer_time: 4
      - name: "East Terminal"
        lines: ["L2", "L5", "L7"]
        pulse_minute: 30  # Half-hour offset
        buffer_time: 5

    # Automatic detection based on schedule analysis
    auto_detect:
      enabled: true
      max_buffer_threshold: 8  # minutes - max time between arrival and departure to be considered timed
      min_services_per_hour: 1  # minimum frequency to analyze
```

---

## 15. References

### Academic Papers and Journal Articles

<a id="ref-abrantes2011"></a>
Abrantes, P. A. L., & Wardman, M. R. (2011). Meta-analysis of UK values of travel time: An update. *Transportation Research Part A: Policy and Practice*, 45(1), 1–17. https://doi.org/10.1016/j.tra.2010.08.003

<a id="ref-ansari2020"></a>
Ansari Esfeh, M., Wirasinghe, S. C., Saidi, S., & Kattan, L. (2020). Waiting time and headway modelling for urban transit systems – a critical review and proposed approach. *Transport Reviews*, 41(2), 141–163. https://doi.org/10.1080/01441647.2020.1806942

<a id="ref-ansari2021"></a>
Ansari Esfeh, M., Kattan, L., Lam, W. H. K., Salari, M., & Ansari Esfe, R. (2021). Waiting time and headway modeling considering unreliability in transit service. *Transportation Research Part A: Policy and Practice*, 155, 166–182. https://doi.org/10.1016/j.tra.2021.11.005

<a id="ref-brands2022"></a>
Brands, T., Dixit, M., & van Oort, N. (2022). Perceived and actual travel times in a multi-modal urban public transport network: Comparing survey and AVL data. *Public Transport*, 14, 315–334. https://doi.org/10.1007/s12469-022-00298-0

<a id="ref-cheng2016"></a>
Cheng, Y.-H., & Tseng, W.-C. (2016). Exploring the effects of perceived values, free bus transfer, and penalties on intermodal metro–bus transfer users' intention. *Transport Policy*, 47, 61–71. https://doi.org/10.1016/j.tranpol.2015.12.001

<a id="ref-fan2016"></a>
Fan, Y., Guthrie, A., & Levinson, D. (2016). Waiting time perceptions at transit stops and stations: Effects of basic amenities, gender, and security. *Transportation Research Part A: Policy and Practice*, 88, 251–264. https://doi.org/10.1016/j.tra.2016.04.012

<a id="ref-garcia2018"></a>
García-Martínez, A., Cascajo, R., Jara-Díaz, S. R., Chowdhury, S., & Monzón, A. (2018). Transfer penalties in multimodal public transport networks. *Transportation Research Part A: Policy and Practice*, 114, 52–66. https://doi.org/10.1016/j.tra.2018.01.016

<a id="ref-guo2004"></a>
Guo, Z., & Wilson, N. H. M. (2004). Assessment of the transfer penalty for transit trips: A GIS-based disaggregate modeling approach. *Transportation Research Record: Journal of the Transportation Research Board*, 1872(1), 10–18. https://doi.org/10.3141/1872-02

<a id="ref-guo2011"></a>
Guo, Z., & Wilson, N. H. M. (2011). Assessing the cost of transfer inconvenience in public transport systems: A case study of the London Underground. *Transportation Research Part A: Policy and Practice*, 45(2), 91–104. https://doi.org/10.1016/j.tra.2010.11.002

<a id="ref-hadas2019"></a>
Hadas, Y., & Ceder, A. (2019). Public transport accessibility measure based on weighted door to door travel time. *Computers, Environment and Urban Systems*, 74, 87–100. https://doi.org/10.1016/j.compenvurbsys.2018.12.006

<a id="ref-hoogendoorn2005"></a>
Hoogendoorn-Lanser, S., van Nes, R., & Bovy, P. H. L. (2005). Path size modeling in multimodal route choice analysis. *Transportation Research Record: Journal of the Transportation Research Board*, 1921(1), 27–34. https://doi.org/10.1177/0361198105192100104

<a id="ref-hoogendoorn2006"></a>
Hoogendoorn-Lanser, S., van Nes, R., & Bovy, P. H. L. (2006). Modelling route choice behaviour in multi-modal transport networks. *Transportation*, 33(1), 3–28. https://doi.org/10.1007/s11116-004-7963-2

<a id="ref-hoogendoorn2006b"></a>
Hoogendoorn-Lanser, S., van Nes, R., & Hoogendoorn, S. P. (2006). Modeling transfers in multimodal trips: Explaining correlations. *Transportation Research Record: Journal of the Transportation Research Board*, 1985(1), 144–153. https://doi.org/10.1177/0361198106198500117

<a id="ref-jara2022"></a>
Jara-Díaz, S. R., Monzón, A., Cascajo, R., & García-Martínez, A. (2022). An international time equivalency of the pure transfer penalty in urban transit trips: Closing the gap. *Transport Policy*, 125, 48–55. https://doi.org/10.1016/j.tranpol.2022.05.012

<a id="ref-leurent2022"></a>
Leurent, F. (2022). How do individual walk lengths and speeds, together with alighting flow, determine the platform egress times of train users? *Journal of Advanced Transportation*, 2022, Article 3633293. https://doi.org/10.1155/2022/3633293

<a id="ref-litman2023"></a>
Litman, T. (2023). *Valuing transit service quality improvements*. Victoria Transport Policy Institute. https://www.vtpi.org/traveltime.pdf

<a id="ref-paris2022"></a>
Luo, D., Bonnetain, L., Cats, O., & van Lint, J. W. C. (2022). Estimation of transfer time from multimodal transit services in the Paris region. *Transportation Research Procedia*, 62, 593–600. https://doi.org/10.3390/futuretransp2040049

<a id="ref-moyano2019"></a>
Moyano, A., Moya-Gómez, B., & Gutiérrez, J. (2019). Access and egress times to high-speed rail stations: A spatiotemporal accessibility analysis. *Journal of Transport Geography*, 73, 84–93. https://doi.org/10.1016/j.jtrangeo.2018.10.010

<a id="ref-schakenbos2016"></a>
Schakenbos, R., La Paix, L., Nijenstein, S., & Geurs, K. T. (2016). Valuation of a transfer in a multimodal public transport trip. *Transport Policy*, 46, 72–81. https://doi.org/10.1016/j.tranpol.2015.11.008

<a id="ref-wardman2001"></a>
Wardman, M. (2001). A review of British evidence on time and service quality valuations. *Transportation Research Part E: Logistics and Transportation Review*, 37(2–3), 107–128. https://doi.org/10.1016/S1366-5545(00)00012-0

<a id="ref-wardman2004"></a>
Wardman, M. (2004). Public transport values of time. *Transport Policy*, 11(4), 363–377. https://doi.org/10.1016/j.tranpol.2004.05.001

<a id="ref-wardman2011"></a>
Wardman, M., & Whelan, G. (2011). Twenty years of rail crowding valuation studies: Evidence and lessons from British experience. *Transport Reviews*, 31(3), 379–398. https://doi.org/10.1080/01441647.2010.519127

<a id="ref-wardman2022"></a>
Wardman, M., Toner, J., & Fearnley, N. (2022). Meta-analysis of British time-related demand elasticity evidence: An update. *Transportation Research Part A: Policy and Practice*, 157, 1–18. https://doi.org/10.1016/j.tra.2022.01.021

<a id="ref-worldbank2024"></a>
World Bank. (2024). *Meta-analysis of the value of travel time savings in low- and middle-income countries*. Washington, DC: World Bank Group. https://documents1.worldbank.org/curated/en/099032124211022462/pdf/P1775471cf971e0ee1becd1a1faab55d1d7.pdf

<a id="ref-yap2022a"></a>
Yap, M., Cats, O., & van Arem, B. (2022). Perception of overlap in multi-modal urban transit route choice. *Transportmetrica A: Transport Science*, 18(3), 1374–1399. https://doi.org/10.1080/23249935.2021.2005180

<a id="ref-yap2022b"></a>
Yap, M., Luo, D., van Oort, N., & Cats, O. (2022). Evaluating the impact of waiting time reliability on route choice using smart card data. *Transportmetrica A: Transport Science*, 19(2). https://doi.org/10.1080/23249935.2022.2028929

<a id="ref-zhang2024"></a>
Zhang, J., Li, X., Shen, X., & Liu, Z. (2024). Understanding heterogeneous passenger route choice in municipal rail transit with express and local trains: An empirical study in Shanghai. *Urban Rail Transit*, 10, 96–112. https://doi.org/10.1007/s40864-024-00214-8

### Planning Guides and Technical Standards

<a id="ref-atap2025"></a>
Australian Transport Assessment and Planning (ATAP). (2025). *Travel demand modelling guidelines, Appendix B: Mode-specific parameters*. Transport and Infrastructure Council. https://www.atap.gov.au/

<a id="ref-cgsp2013"></a>
Commissariat Général à la Stratégie et à la Prospective (CGSP). (2013). *Éléments pour une révision de la valeur du temps* [Elements for a revision of the value of time]. Paris: France Stratégie. https://www.strategie.gouv.fr/

<a id="ref-cmap2022"></a>
Chicago Metropolitan Agency for Planning (CMAP). (2022). *ActivitySim activity-based model technical description*. Chicago, IL: CMAP. https://cmap.illinois.gov/

<a id="ref-tcrp2013"></a>
Transportation Research Board. (2013). *TCRP Report 95: Transit Cooperative Research Program – Traveler response to transportation system changes*. Washington, DC: National Academies Press. https://www.trb.org/Publications/Blurbs/169437.aspx

<a id="ref-tfresource"></a>
Travel Forecasting Resource. (n.d.). *Transit path parameters*. TFResource.org. https://tfresource.org/topics/Transit_Path_Parameters

<a id="ref-usdot2016"></a>
U.S. Department of Transportation. (2016). *Revised departmental guidance on valuation of travel time in economic analysis*. Washington, DC: Office of the Secretary. https://www.transportation.gov/sites/dot.gov/files/docs/2016%20Revised%20Value%20of%20Travel%20Time%20Guidance.pdf

<a id="ref-webtag2017"></a>
UK Department for Transport. (2017). *TAG data book* (WebTAG). Transport Analysis Guidance. https://www.gov.uk/government/publications/tag-data-book

### Integrated Timetables and Timed Transfers

Abkowitz, M., Josef, R., Tozzi, J., & Driscoll, M. K. (1987). Operational feasibility of timed transfer in transit systems. *Journal of Transportation Engineering*, 113(2), 168–177. https://doi.org/10.1061/(ASCE)0733-947X(1987)113:2(168)

Ceder, A., Golany, B., & Tal, O. (2001). Creating bus timetables with maximal synchronization. *Transportation Research Part A: Policy and Practice*, 35(10), 913–928. https://doi.org/10.1016/S0965-8564(00)00032-X

Daganzo, C. F., & Anderson, P. (2016). Coordinated transit scheduling. *Transportation Science*, 50(3), 1084–1096.

Kyte, M., Stoner, J., & Cryer, J. (1982). *A time-transfer system for public transit*. U.S. Urban Mass Transportation Administration. https://trid.trb.org/view/183344

Müller, T. H. J., & Furth, P. G. (2009). Transfer scheduling and control to reduce passenger waiting time. *Transportation Research Record: Journal of the Transportation Research Board*, 2112(1), 111–118. https://doi.org/10.3141/2112-14

Schöbel, A. (2012). Line planning in public transportation: Models and methods. *OR Spectrum*, 34(3), 491–510. https://doi.org/10.1007/s00291-011-0251-6

Wong, R. C. W., Yuen, T. W. Y., Fung, K. W., & Leung, J. M. Y. (2008). Optimizing timetable synchronization for rail mass transit. *Transportation Science*, 42(1), 57–69. https://doi.org/10.1287/trsc.1070.0200

### Online Resources on Integrated Timetables

de Kemmeter, F. (2023). The integrated clockface timetable. *Mediarail.be*. https://mediarail.wordpress.com/integrated-clockface-timetable/

Levy, A. (2019). The Swiss-German model of public transport. *Pedestrian Observations*. https://pedestrianobservations.com/

Walker, J. (2012). Timed connections vs. high frequency. *Human Transit*. https://humantransit.org/

### Other Sources

<a id="ref-humantransit"></a>
Walker, J. (n.d.). Transfer penalties and connections. *Human Transit* [Blog]. https://humantransit.org/

<a id="ref-pedestrianobs"></a>
Levy, A. (n.d.). Frequency is relative. *Pedestrian Observations* [Blog]. https://pedestrianobservations.com/

<a id="ref-zukunft"></a>
Zukunft Mobilität. (n.d.). *Umsteigewiderstände zwischen ÖPNV und Zubringerdiensten* [Transfer resistance between public transit and feeder services]. https://www.zukunft-mobilitaet.net/

---

## Appendix: Parameter Quick Reference Card

### For Quick Implementation

| Parameter | Conservative | Moderate | Aggressive |
|-----------|-------------|----------|------------|
| Wait multiplier (initial) | 2.5× | 2.0× | 1.5× |
| Wait multiplier (transfer) | 2.8× | 2.2× | 1.7× |
| Walk multiplier (access/egress) | 2.5× | 2.0× | 1.5× |
| Walk multiplier (transfer) | 3.0× | 2.2× | 1.7× |
| Transfer penalty (good) | 8 min | 10 min | 5 min |
| Transfer penalty (average) | 15 min | 12 min | 8 min |
| Transfer penalty (poor) | 20 min | 18 min | 12 min |
| VOT (CAD/hour) | $12 | $16 | $20 |

**Conservative:** Higher multipliers → penalizes out-of-vehicle time more → favors direct routes

**Aggressive:** Lower multipliers → transfer-based networks more competitive

---
