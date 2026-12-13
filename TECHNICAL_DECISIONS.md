ID	Technical decision	Rationale
TD-001	Remove exact duplicate records	Reduce redundant observations
TD-002	Retain repeated PCA signatures	Insufficient evidence to classify them as duplicate transactions
TD-003	Retain all 28 PCA features	No sufficient evidence supporting premature feature elimination
TD-004	Retain transaction amount	Potential nonlinear and interaction effects
TD-005	Evaluate cyclical temporal features	Observed temporal association with fraud
TD-006	Prioritise average precision	Extreme target class imbalance
TD-007	Include precision@K and recall@K	Operational investigation constraints
TD-008	Evaluate group-aware validation	Potential cross-partition signature overlap
TD-009	Evaluate chronological validation	Temporal generalisation assessment
TD-010	Apply training-only preprocessing	Prevent preprocessing-related data leakage
TD-011	Disclose full-dataset EDA	Transparency regarding exploratory exposure
TD-012	Investigate cost-sensitive decisions	Improve operational resource allocation