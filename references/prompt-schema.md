# Prompt Schema

Use this schema for structured video prompts. Adapt field names as needed, but keep the intent.

```json
{
  "project": {
    "name": "Project_Name",
    "format": "Remotion video prompt | HyperFrames video prompt | motion typography animation | product launch video",
    "goal": "One-sentence objective for the video.",
    "duration_seconds": 15,
    "fps": 30,
    "aspect_ratio": "16:9",
    "resolution": { "width": 1920, "height": 1080 }
  },
  "brand_style": {
    "site_reference": "https://example.com/",
    "must_match_brand": true,
    "visual_direction": "Concrete visual language: layout, mood, materials, spacing, UI style.",
    "colors": {
      "background": "#F6F5F3",
      "primary_text": "#2E2E2E",
      "card": "#FFFFFF",
      "border": "#E0E0E0",
      "accent": "#936CEB"
    },
    "typography": {
      "primary_font": "DM Sans",
      "secondary_font": "Inter",
      "style": "large bold kinetic typography, tight tracking, premium SaaS text"
    },
    "ui_elements": ["rounded cards", "pill badges", "dashboard widgets", "CTA buttons"],
    "do_not_use": ["generic neon", "cyberpunk", "cartoon visuals", "dark hacker terminal"]
  },
  "script": {
    "voiceover": ["Line 1", "Line 2"],
    "on_screen_text": ["Headline 1", "Headline 2"]
  },
  "audio": {
    "voiceover_style": "confident modern SaaS voice",
    "music": "minimal premium tech beat",
    "sound_effects": ["soft UI click", "subtle whoosh", "bass hit"]
  },
  "motion_language": {
    "style": "premium SaaS motion | kinetic typography | cinematic launch | startup keynote",
    "transitions": ["masked text reveal", "card pop", "snap zoom", "palette inversion"],
    "easing": "spring and smooth cubic-bezier",
    "timing_rules": ["Readable holds", "beat synced transitions", "avoid chaotic movement"]
  },
  "scenes": [
    {
      "scene": 1,
      "time": "0:00-0:03",
      "voiceover": "Narration line.",
      "on_screen_text": "Visible text.",
      "visual": "What appears on screen.",
      "animation": "How it moves.",
      "typography": "Type treatment for this scene.",
      "implementation_notes": "Remotion/HyperFrames-specific notes."
    }
  ],
  "component_library": ["integration chips", "status widgets", "analytics cards"],
  "final_output_requirements": {
    "must_match_brand": true,
    "must_have_premium_typography": true,
    "must_keep_text_readable": true
  }
}
```

## Scene timing guidance

- 15 sec: 5–7 scenes, fast readable cuts.
- 18 sec: 6 scenes, ad-like pacing.
- 25–30 sec: 6–8 scenes, room for cinematic setup and product proof.
- Leave the final 0.5–1.5 sec as a clean brand/CTA hold.

## Prompt quality checklist

- Is the visual style specific enough to prevent generic tech visuals?
- Are colors and typography named?
- Is each scene timestamped?
- Does every scene include both visual composition and animation behavior?
- Are implementation notes practical for Remotion/HyperFrames?
- Are avoid-list and acceptance criteria included?
