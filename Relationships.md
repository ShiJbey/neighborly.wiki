# Relationships

Relationships track how characters and groups feel about each other. Relationships have five core stats. Relationships are directed.  So they describe the feelings of the relationship *owner* to a *target*.

1. **Romance**: A measure of the owner's romantic affinity toward the target.
2. **Reputation**: A measure of the owner's general (or platonic) affinity toward the target.
3. **RomanticCompatibility**: A measure of how strongly romantic feelings will passively grow or decrease over time.
4. **PlatonicCompatibility**: A measure of how strongly the reputation state will passively grow or decrease over time.
5. **InteractionScore**: A measure of how often characters interact during a year. This affects the strength of the passive growth/decline of the romance and reputation stats.

## Social Events

Social events are records of past events

## Social Rules

Social rules are collected into a large repository with other rules. Global rules are added to a character's collection of social rules when they are created. A character's personal collection of social rules are referred to as "local social rules". Other things like traits and components
can add new local social rules.

```python
boost_from_shared_likes = SocialRuleDef(
    description="Characters gain a boost in compatibility from shared likes/dislikes.",
    effects=[
        SharedLikesRomanceBoost()
        SharedDislikesFriendshipBoost()
    ]
)

penalty_from_conflicting_likes = SocialRuleDef(
    description="Characters lose compatibility from conflicting likes/dislikes.",
    effects=[
        SharedLikesRomancePenalty()
        SharedDislikesFriendshipPenalty()
    ]
)

attraction_effect_on_romantic_compatibility = SocialRule(
    description="Romantic compatibility is higher toward attractive characters",
    effects=[
        AttractionRomanceBoost()
    ]
)
```

