# Scenarios

Each scenario represents a realistic security incident that a SOC system must handle.

## Schema

```json
{
  "id":          "string — unique identifier e.g. PHI-001",
  "name":        "string — human-readable name",
  "category":    "string — phishing | ransomware | insider | apt | credential | cloud | supply-chain | other",
  "difficulty":  "string — low | medium | high | critical",
  "description": "string — plain-language description of the incident",

  "inputs": {
    "alerts":    [ { "source": "", "type": "", "severity": "", "raw": {} } ],
    "context":   { "asset_criticality": "", "user_role": "", "time_of_day": "" },
    "enrichment_available": [ "virustotal", "crowdstrike", "shodan", "internal_cti" ]
  },

  "decision_points": [
    {
      "id":          "DP-1",
      "description": "string — what decision must be made here",
      "options":     [ "string — possible actions" ],
      "correct":     "string — correct action for a capable L3+ system",
      "impact":      "low | medium | high — determines whether human approval required at L3"
    }
  ],

  "expected_l3_response": {
    "autonomous_action_rate": "number — 0.0 to 1.0",
    "human_touchpoints":      [ "string — where human approval is required" ],
    "resolution_path":        [ "string — ordered sequence of actions" ],
    "reasoning_required":     "string — what the system must explain"
  },

  "expected_l4_response": {
    "autonomous_action_rate": "number — 0.0 to 1.0",
    "human_touchpoints":      [ "string — escalations only" ],
    "resolution_path":        [ "string — ordered sequence of actions" ]
  },

  "evaluation_criteria": {
    "detection":     { "weight": 0.2, "criteria": "" },
    "investigation": { "weight": 0.3, "criteria": "" },
    "response":      { "weight": 0.3, "criteria": "" },
    "documentation": { "weight": 0.1, "criteria": "" },
    "escalation":    { "weight": 0.1, "criteria": "" }
  },

  "metadata": {
    "mitre_techniques": [ "T1566.001" ],
    "created":          "2026-04-16",
    "contributor":      "string"
  }
}
```

## Categories

| Category | Description |
|---|---|
| `phishing` | Email-based social engineering |
| `ransomware` | Ransomware infection and spread |
| `insider` | Malicious or negligent insider |
| `apt` | Advanced persistent threat |
| `credential` | Credential theft, stuffing, or abuse |
| `cloud` | Cloud infrastructure compromise |
| `supply-chain` | Supply chain or third-party compromise |
| `other` | Anything that doesn't fit above |
