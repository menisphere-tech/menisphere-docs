# GenKrishi — Product Brief

*Status: Product direction / working brief*  
*Last updated: 2026-12-09*

## Product summary

GenKrishi is an agriculture-focused digital platform initiative by Menisphere Technologies. Its goal is to make useful agricultural information and digital connections easier for farmers and buyers to access.

## Problem space

Farmers may need to consult multiple sources for crop-related guidance, local weather, market information and buyer discovery. Information can be difficult to interpret or may not be specific to a farmer’s location and crop.

GenKrishi’s product direction is to bring selected tools and connections into a more accessible digital experience.

## Intended users

### Farmers
People seeking practical crop information, local context and ways to share or market their produce.

### Buyers
People or businesses looking to discover farmers and communicate about produce availability, category and quantity.

## Product principles

1. **Local relevance:** Prioritise location, crop and season when relevant.
2. **Explain uncertainty:** Show data source, freshness and limitations where possible.
3. **Accessible by design:** Support clear language, mobile-first flows and regional-language direction.
4. **Trust and safety:** Make user identity, content and buyer interactions understandable.
5. **Useful in imperfect conditions:** Design meaningful empty, loading, offline and unavailable states.

## Capability areas

The following are product direction areas. Confirm current release status before presenting any item as shipped.

| Capability | Intended value | Status |
| --- | --- | --- |
| Crop-health assistance | Help users understand possible crop issues from submitted images and context | Verify current implementation |
| Crop advisory | Provide crop-specific guidance with clear limitations | Verify current implementation |
| Weather information | Surface weather relevant to the user's location | Verify data source and coverage |
| Market information | Help users review crop prices and market context | Verify source, freshness and availability |
| Farmer-to-buyer discovery | Support produce discovery and direct communication | Verify current workflows |
| Community content | Let users share updates and agricultural experiences | Verify current implementation |
| AI assistant | Provide conversational help for agricultural questions | Verify model, safeguards and supported languages |

## MVP experience

A focused initial experience should help a farmer:

1. Set or confirm their location and preferred language.
2. See relevant weather and agricultural information.
3. Access crop-health or advisory tools.
4. Review market information with clear source and timestamp.
5. Create a produce post or discover relevant buyers, if the marketplace workflow is available.

Avoid adding features to the first-use experience that distract from these primary tasks.

## Trust and data requirements

- Explain how location, images, profile information and user-generated content are used.
- Request permissions only when a feature needs them.
- Provide a way to report inappropriate or misleading content.
- Clearly label AI-generated guidance and encourage expert support for high-impact decisions.
- Display market-data source and last-updated time.
- Do not imply price predictions or crop diagnosis are guaranteed.

## Success measures to define

Before launch, establish baselines and targets for:

- Successful onboarding completion
- Weekly active farmers
- Repeat use of core agricultural tools
- Successful produce-post creation
- Buyer-farmer contact initiation
- User-reported usefulness and trust
- Data freshness and feature reliability

Do not publish numeric targets until they are agreed and measurable.

## Open decisions

- Initial launch geography and supported languages
- Verified data providers and service-level expectations
- Feature scope for the first public release
- Marketplace moderation and dispute handling
- AI evaluation and escalation approach
- Monetisation model and pricing, if applicable

## Release readiness checklist

- [ ] Feature status confirmed against the production build
- [ ] Data sources and freshness disclosed
- [ ] Privacy and terms reviewed for actual product behaviour
- [ ] Empty, error and offline states tested
- [ ] Accessibility and regional-language review completed
- [ ] Support and feedback channels established
