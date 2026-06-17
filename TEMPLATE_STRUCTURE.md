# Delusionify Templates – Complete Structure & Workflow

## Template Organization

All templates organized by lifestyle category. Each folder contains 5 preset images for that setting.

```
templates/
├── supercars/
├── yachts/
├── helicopters/
├── private_jets/
├── mansions/
├── pools/
├── infinity_pools/
├── 5star_hotels/
├── beaches/
├── mountains/
├── villas/
├── penthouse_apartments/
├── nightclubs/
├── casinos/
├── restaurants/
├── spas/
├── fashion_shows/
├── luxury_cars_interior/
├── exotic_locations/
├── famous_landmarks/
├── private_islands/
├── ski_resorts/
├── wine_cellars/
├── art_galleries/
└── README.md (this file)
```

---

## Phase 1: Preset Image Templates (Current MVP)

**Workflow:**
```
User uploads selfie
    ↓
InsightFace extracts face + embedding
    ↓
User selects category + specific template image
    ↓
FLUX receives: face embedding + template image + scene prompt
    ↓
FLUX generates: User's face naturally placed in scene
    ↓
Result: Photorealistic image of user in that setting
```

**Example:**
- User selects: Supercars → Ferrari
- Template image: Red Ferrari in Monaco garage
- Face embedding: User's facial features
- FLUX prompt: "User sitting in luxury red Ferrari, Monaco, cinematic lighting, high-end photography"
- Output: User's face in that Ferrari scene

---

## Phase 2: Prompt-Based Generation (Next)

**Workflow:**
```
User uploads selfie
    ↓
User writes custom prompt: "Me on a yacht in the Caribbean at sunset"
    ↓
GPT enhances prompt to scene description:
  "Person on a luxury yacht in crystal-clear Caribbean waters, 
   golden sunset lighting, cocktail in hand, premium yacht interior, 
   cinematic photography, influencer aesthetic"
    ↓
FLUX receives: face embedding + enhanced prompt (no template image)
    ↓
FLUX generates: Completely custom scene with user's face
    ↓
Result: AI-created custom lifestyle image
```

**Difference from Phase 1:**
- Phase 1: User chooses preset image → FLUX adapts it
- Phase 2: User describes scene → FLUX creates from scratch
- Phase 2 allows infinite variations (not limited to preset templates)

---

## Phase 3: Selfie to Video Clip (Future)

**Workflow:**
```
User uploads selfie
    ↓
InsightFace extracts face embedding
    ↓
User selects video template (or uploads existing video):
  - Instagram Reel
  - TikTok video
  - Facebook Story
  - YouTube Short
  - Custom video clip
    ↓
LivePortrait or Kling API:
  - Detects faces in video
  - Replaces with user's face (using embedding)
  - Preserves all motion/expressions
    ↓
Video optimizer:
  - Aspect ratio conversion:
    - TikTok: 9:16 (vertical)
    - Instagram Story: 9:16 (vertical)
    - Instagram Reel: 9:16 (vertical)
    - Facebook: 1:1 or 16:9
    - YouTube: 16:9
  - Duration trim: 5-8 seconds
  - Add captions if needed
  - Optimize audio
    ↓
Result: User's face in luxury video clip, optimized for each platform
```

**Example:**
- User uploads selfie
- Selects: "Yacht party TikTok video"
- System downloads royalty-free yacht party video (or user uploads)
- LivePortrait replaces faces in video with user's face
- Output: User in yacht party TikTok, 9:16 vertical, 8 seconds
- User downloads and posts to Instagram Reels/TikTok

---

## Template Categories (23 Total)

### 1. **SUPERCARS** (5 images)
**Concept:** User in ultra-luxury supercars  
**Settings Ideas:**
- Lamborghini Aventador in Monaco garage
- Ferrari 488 on coastal Italian highway
- Bugatti Chiron in private hangar
- Porsche 911 Turbo in urban penthouse parking
- McLaren P1 in underground luxury garage

**FLUX Prompt Template:**
```
"User sitting in luxury [SUPERCAR_MODEL], [LOCATION], 
cinematic photography, premium automotive aesthetic, 
high-end lighting, exclusive, aspirational"
```

**Image Details:**
- Bright, clear daylight (supercars look best in sun)
- Show car interior and user's position clearly
- Iconic locations (Monaco, coastal roads, parking garages)
- Include some context (scenery, other cars, exclusivity markers)

---

### 2. **YACHTS** (5 images)
**Concept:** User on luxury mega-yachts  
**Settings Ideas:**
- Superyacht deck, Mediterranean waters
- Yacht interior lounge, crystal-clear waters
- Yacht jet ski area, tropical location
- Yacht dining deck, sunset, formal wear
- Yacht master bedroom view, ocean horizon

**FLUX Prompt Template:**
```
"User on deck of luxury superyacht, [LOCATION], 
crystal-clear waters, golden hour lighting, 
premium yacht lifestyle, cinematic photography"
```

---

### 3. **HELICOPTERS** (5 images)
**Concept:** User in helicopter cockpit or cabin  
**Settings Ideas:**
- Inside helicopter cockpit, mountain views
- Helicopter cabin interior, city skyline below
- Helicopter skid, mountain landscape
- Helicopter interior luxury cabin, sunset
- Helicopter door open, aerial city view

**FLUX Prompt Template:**
```
"User inside luxury helicopter, [VIEW_BELOW], 
aerial perspective, cockpit or cabin, 
cinematic photography, exclusive travel"
```

---

### 4. **PRIVATE JETS** (5 images)
**Concept:** User in private jet cabin  
**Settings Ideas:**
- Jet cabin seating, clouds visible through window
- Jet interior lounge, premium furniture
- Jet bedroom suite, luxury interior
- Jet cockpit with pilot view
- Jet staircase exit, airport tarmac

**FLUX Prompt Template:**
```
"User in luxury private jet cabin, [SETTING], 
premium interior, fine dining or lounge area, 
cinematic lighting, exclusive travel aesthetic"
```

---

### 5. **MANSIONS** (5 images)
**Concept:** User in sprawling luxury estates  
**Settings Ideas:**
- Modern mansion foyer, double staircase
- Mansion pool area, manicured gardens
- Mansion living room, floor-to-ceiling windows
- Mansion bedroom, panoramic views
- Mansion outdoor terrace, landscape vista

**FLUX Prompt Template:**
```
"User in luxury mansion, [ROOM], 
high-end architecture, premium furnishings, 
cinematic lighting, exclusive real estate aesthetic"
```

---

### 6. **POOLS** (5 images)
**Concept:** User by resort-style pools  
**Settings Ideas:**
- Olympic-size hotel pool, tropical resort
- Heated indoor pool, modern mansion
- Beach club pool, white sand visible
- Pool with lounge area, summer aesthetic
- Underground spa pool, luxury wellness

**FLUX Prompt Template:**
```
"User by luxury resort pool, [SETTING], 
crystal-clear water, perfect weather, 
summer aesthetic, premium resort photography"
```

---

### 7. **INFINITY POOLS** (5 images)
**Concept:** Iconic zero-edge pools overlooking vistas  
**Settings Ideas:**
- Cliffside infinity pool, ocean horizon
- Mountain infinity pool, valley view
- City-overlook infinity pool, skyline
- Resort infinity pool, tropical beach
- Private villa infinity pool, sunset

**FLUX Prompt Template:**
```
"User in infinity pool overlooking [VISTA], 
modern luxury design, endless water illusion, 
sunset/golden hour lighting, aspirational"
```

---

### 8. **5-STAR HOTELS** (5 images)
**Concept:** User in iconic luxury hotel settings  
**Settings Ideas:**
- Hotel suite bedroom, premium furnishings
- Hotel rooftop bar, city skyline
- Hotel spa/wellness area, serene interior
- Hotel lobby, grand architecture
- Hotel private lounge, exclusive access

**FLUX Prompt Template:**
```
"User in luxury 5-star hotel [AREA], 
premium interior design, high-end hospitality, 
cinematic photography, exclusive experience"
```

---

### 9. **BEACHES** (5 images)
**Concept:** User on exclusive private beaches  
**Settings Ideas:**
- Private beach cove, crystal water
- Tropical island beach, palm trees
- Maldives beach, overwater bungalow
- Mediterranean beach, sunset
- Caribbean private beach, white sand

**FLUX Prompt Template:**
```
"User on exclusive private beach in [LOCATION], 
crystal-clear turquoise water, white sand, 
luxury paradise aesthetic, premium travel photography"
```

---

### 10. **MOUNTAINS** (5 images)
**Concept:** User in luxurious mountain settings  
**Settings Ideas:**
- Mountain lodge interior, fireplace
- Alpine peak, exclusive mountain home
- Ski resort luxury lodge, snow views
- Mountain villa terrace, valley view
- Mountain private retreat, nature backdrop

**FLUX Prompt Template:**
```
"User in luxury mountain setting [LOCATION], 
alpine architecture, premium interior, 
mountain vista, cinematic photography, 
exclusive mountain lifestyle"
```

---

### 11. **VILLAS** (5 images)
**Concept:** User in exclusive private villas  
**Settings Ideas:**
- Tropical villa interior, open-air design
- Mediterranean villa terrace, sea view
- Modern villa living space, minimalist luxury
- Villa garden courtyard, fountain, greenery
- Villa bedroom with terrace view

**FLUX Prompt Template:**
```
"User in luxury private villa, [LOCATION], 
premium architecture, exclusive design, 
scenic terrace/view, cinematic photography"
```

---

### 12. **PENTHOUSE APARTMENTS** (5 images)
**Concept:** User in high-rise luxury penthouses  
**Settings Ideas:**
- NYC penthouse with skyline view
- Dubai penthouse, city lights below
- London penthouse, Thames view
- LA penthouse, Hollywood sign visible
- Singapore penthouse, skyline interior

**FLUX Prompt Template:**
```
"User in luxury penthouse apartment, [CITY], 
floor-to-ceiling windows, city skyline view, 
modern premium interior, cinematic nighttime lighting"
```

---

### 13. **NIGHTCLUBS** (5 images)
**Concept:** User in exclusive VIP nightclub settings  
**Settings Ideas:**
- Exclusive nightclub VIP booth
- Rooftop club, city lights below
- Underground luxury club, premium interior
- Pool party nightclub, summer vibes
- Private club lounge, exclusive aesthetic

**FLUX Prompt Template:**
```
"User in exclusive VIP nightclub, [SETTING], 
premium interior design, atmospheric lighting, 
exclusive party aesthetic, cinematic photography"
```

---

### 14. **CASINOS** (5 images)
**Concept:** User in high-end casino environments  
**Settings Ideas:**
- Casino high-roller table room
- Luxury casino lobby, grand architecture
- Casino private gaming room, exclusive
- Casino cocktail lounge, premium seating
- Casino entrance, sophistication

**FLUX Prompt Template:**
```
"User in exclusive casino, [SETTING], 
sophisticated interior design, premium lighting, 
high-roller aesthetic, luxury photography"
```

---

### 15. **RESTAURANTS** (5 images)
**Concept:** User at Michelin-starred and luxury restaurants  
**Settings Ideas:**
- Michelin 3-star restaurant interior
- Rooftop restaurant, city view, fine dining
- Beachfront luxury restaurant, sunset
- Private dining room, exclusive service
- Wine cellar dining, underground luxury

**FLUX Prompt Template:**
```
"User at exclusive luxury restaurant [NAME/TYPE], 
fine dining aesthetic, premium plating, 
sophisticated ambiance, cinematic photography"
```

---

### 16. **SPAS & WELLNESS** (5 images)
**Concept:** User in ultra-luxe spa and wellness centers  
**Settings Ideas:**
- Modern spa treatment room, zen aesthetic
- Luxury spa pool area, water features
- Spa sauna/steam room, premium design
- Wellness retreat indoor/outdoor space
- Private spa suite, personalized luxury

**FLUX Prompt Template:**
```
"User in luxury spa/wellness center, 
serene premium design, wellness aesthetic, 
spa treatment or relaxation area, 
cinematic tranquil photography"
```

---

### 17. **FASHION SHOWS** (5 images)
**Concept:** User as attendee/model at high fashion events  
**Settings Ideas:**
- Fashion week front row seating
- Runway model walking, luxury fashion
- Backstage fashion show, designer aesthetic
- Fashion gala, red carpet entry
- Designer studio fitting, haute couture

**FLUX Prompt Template:**
```
"User at exclusive fashion event, [SETTING], 
high-end fashion aesthetic, premium clothing, 
luxury photography, aspirational style"
```

---

### 18. **LUXURY CAR INTERIORS** (5 images)
**Concept:** User inside premium car cabins  
**Settings Ideas:**
- Rolls-Royce interior, luxury seating
- Bentley cabin, premium leather
- Mercedes S-Class interior, sophistication
- Aston Martin cockpit, luxury driving
- Custom luxury car interior, personalization

**FLUX Prompt Template:**
```
"User inside luxury car [MODEL] interior, 
premium leather/materials, sophisticated cabin design, 
cinematic automotive photography"
```

---

### 19. **EXOTIC LOCATIONS** (5 images)
**Concept:** User at iconic luxury destinations  
**Settings Ideas:**
- Eiffel Tower exclusive access, evening
- Dubai Burj Khalifa observation deck
- Santorini luxury villa, sunset
- Tokyo luxury hotel rooftop, night
- Monaco casino steps, formal attire

**FLUX Prompt Template:**
```
"User at iconic luxury destination [LOCATION], 
exclusive access, signature aesthetic, 
cinematic travel photography, aspirational"
```

---

### 20. **FAMOUS LANDMARKS** (5 images)
**Concept:** User with world-famous landmarks  
**Settings Ideas:**
- Private yacht near Big Ben, London
- Helicopter over Statue of Liberty, NYC
- Private plane tarmac, Eiffel Tower view
- Gondola Venice with luxury setting
- Hot air balloon over Tuscany

**FLUX Prompt Template:**
```
"User at famous landmark [LOCATION], 
luxury access/context, iconic backdrop, 
cinematic travel photography, premium experience"
```

---

### 21. **PRIVATE ISLANDS** (5 images)
**Concept:** User on exclusive private island retreats  
**Settings Ideas:**
- Private island beach, no one else visible
- Private island villa, tropical setting
- Private island dock, seaplane arrival
- Private island pool, ocean view
- Private island sunset, solitude luxury

**FLUX Prompt Template:**
```
"User on exclusive private island [LOCATION], 
pristine nature, solitude luxury, 
exclusive resort/villa backdrop, 
cinematic paradise photography"
```

---

### 22. **SKI RESORTS** (5 images)
**Concept:** User at ultra-luxury alpine ski destinations  
**Settings Ideas:**
- Luxury ski lodge interior, fireplace
- Ski slope with exclusive lodge
- Apres-ski luxury lounge, warm interior
- Mountain ski resort dining, premium
- Private ski chalet, snowy panorama

**FLUX Prompt Template:**
```
"User at exclusive luxury ski resort [LOCATION], 
alpine architecture, snow backdrop, 
luxury apres-ski or lodge interior, 
cinematic winter photography"
```

---

### 23. **WINE CELLARS & VINEYARDS** (5 images)
**Concept:** User in exclusive wine cellars and vineyards  
**Settings Ideas:**
- Luxury wine cellar, aged bottles
- Vineyard estate, rolling hills
- Wine tasting room, private cellar
- Champagne cellar, historic bottles
- Winery mansion interior, wine aesthetic

**FLUX Prompt Template:**
```
"User in exclusive wine cellar/vineyard [LOCATION], 
luxury wine estate, premium architecture, 
wine connoisseur aesthetic, cinematic photography"
```

---

### 24. **ART GALLERIES** (5 images)
**Concept:** User in exclusive art galleries and private collections  
**Settings Ideas:**
- Modern art gallery, contemporary pieces
- Private art collection room, luxury home
- Classical museum, iconic artwork
- Artist studio, creative space
- Art fair VIP area, exclusive previews

**FLUX Prompt Template:**
```
"User in exclusive art gallery/collection, 
[ART_STYLE], premium gallery aesthetic, 
cultural luxury, cinematic photography"
```

---

## Implementation Roadmap

### MVP (Phase 1 - Current)
✅ 11 templates (Founder, Luxury, Travel packs)
- Hardcoded template data with prompts
- Users select → FLUX generates

### Phase 1.5 (Next - This Build)
✅ Expand to 23+ categories
- Add database table: `templates`
- Load template images from folder
- Organize by category in UI
- Update TemplateSelector to show all categories

### Phase 2
- Prompt-based generation (no template image)
- GPT prompt enhancement
- Custom scene creation

### Phase 3
- Video template support
- LivePortrait/Kling integration
- Multi-platform video export (TikTok, Instagram, Facebook formats)

---

## Database Schema (Phase 1.5)

```sql
CREATE TABLE templates (
  id UUID PRIMARY KEY,
  category_name TEXT NOT NULL,        -- "supercars", "yachts", etc.
  template_name TEXT NOT NULL,        -- "Ferrari 488", "Lambo", etc.
  description TEXT,
  image_url TEXT NOT NULL,            -- Storage URL of preset image
  flux_prompt TEXT NOT NULL,          -- Template prompt for FLUX
  image_path TEXT,                    -- Local path for reference
  sort_order INT,                     -- Display order within category
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX templates_category_idx ON templates(category_name);
```

---

## File Structure (Your Repo)

```
templates/
├── supercars/
│   ├── lamborghini_aventador.jpg
│   ├── ferrari_488.jpg
│   ├── bugatti_chiron.jpg
│   ├── porsche_911_turbo.jpg
│   └── mclaren_p1.jpg
├── yachts/
│   ├── superyacht_deck.jpg
│   ├── yacht_lounge.jpg
│   ├── [3 more...]
├── [21 more folders...]
└── TEMPLATE_STRUCTURE.md
```

---

## Next Steps

1. **Gather Images:** You source the 115 images (23 categories × 5 images)
2. **Upload to Supabase:** Store in `templates` storage bucket
3. **Create DB Records:** Insert template metadata into `templates` table
4. **Update UI:** Modify TemplateSelector to fetch from database and display dynamically
5. **Test:** User can browse all 23 categories and generate

---

## Why This Structure?

✅ **Scalable:** Easy to add more categories or images later
✅ **Organized:** Clear folder structure, easy to manage
✅ **Well-documented:** Each category has preset FLUX prompts
✅ **User-friendly:** Clear lifestyle themes, easy to choose
✅ **Database-ready:** Metadata structure prepared for dynamic loading
✅ **Extensible:** Can add filters, favorites, trending templates

---

**You provide the images, the code is ready to use them!** 🚀
