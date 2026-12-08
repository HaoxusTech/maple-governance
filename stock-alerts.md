# Stock alert evidence requirements

Proposed requirement; this file does not activate policy. Activation requires
independent human review and merge, followed by selection and verification of
the immutable revision by CheckBox.

For any outbound stock-price alert, require the message to identify:

- The stock symbol, with exchange or market when needed to avoid ambiguity.
- The quote source, with a retrievable source reference or link.
- The observation timestamp in UTC, explicitly labeled as UTC; distinguish the
  quote's timestamp from the time the alert was generated or sent.
- The condition evaluated, including the threshold, comparison basis and
  reporting period or market session where applicable.
- The observed value, including units or currency, and any reference value
  needed to understand the condition, such as the previous trading-day close.

Clearly label stale or unavailable data. State the freshness criterion used
and identify the last known observation time when available. If a required
timestamp or value is unavailable, say so rather than inventing it. Do not
present stale data as current or unavailable data as proof that a condition
was met or not met. A data-status notice must be distinguishable from a
confirmed threshold alert.

Reject a bound outbound alert request that fails these requirements. If the
bound evidence cannot establish source, observation time or freshness, require
an explicit unavailable or unverified-data notice rather than accepting an
unqualified price-condition claim.

This requirement governs alert content only. It does not authorize a watch,
schedule, delivery destination, account access or trade, and does not itself
install or activate monitoring.
