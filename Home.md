<p align="center">
    <img src="https://i.imgur.com/M5RdOCm.png" alt="NanoECS">
</p>

# Entities
# Components
# Groups
# Collectors
# Component Templates
## Example
```scharp
[NanoEcs.Game]
class Score
{
    int value;
}
```
## Conventions
- No ```class``` or ```fields``` modifiers needed
- Don't put ```component``` prefix at the end.
## Attributes
- If no context-attribute specified, default (first one in settings) context will be chosen
# Dependency Injection
# Best practices