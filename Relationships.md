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

## Factions

Factions are how group-related social rules are implemented in the system. Characters maintain reputations with factions that make them eligible for relationship boosts based on how good or bad the relationship is. These boosts are then added to the `RelationshipModifiers` component and utilized whenever a relationship score needs to be calculated. The `Factions` component maintains references to all factions that a character belongs to. In this way, factions can be used to represent the intersectional social reality of a character. Also, it provides a method for higher-level social structures to influence individual social interactions.

Example modifiers include: LikedBy, LovedBy, DislikedBy, HatedBy, Likes, Loves, Dislikes, Hates.

Currently, I have no clear direction on how exactly the modifiers should be applied since there is the possibility of a *LikedBy* and *Likes* modifier doubling, down on the modifiers. For now, all the indicative verb forms (Likes, Loves, Dislikes, Hates) are static and should represent general rules of engagement.

```python
nobles = ... # Instantiate faction
lessers = ... # Instantiate faction

join_faction(character_a, nobles)
join_faction(character_b, lessers)


character_a.get_component(RelationshipModifiers).add(
    Hates("Lessers"),
)
```
