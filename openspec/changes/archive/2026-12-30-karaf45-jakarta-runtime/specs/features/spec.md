## MODIFIED Requirements

### Requirement: Features SHALL pass Karaf verification
All generated features SHALL pass the Karaf feature verification phase to ensure they can be installed in a Karaf container.

#### Scenario: Feature verification
- **GIVEN** generated feature descriptors
- **WHEN** the Maven verify phase runs
- **THEN** all features resolve successfully against Karaf 4.5.1 framework
