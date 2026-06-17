# Delusionify Templates Directory

This folder contains all preset template images for the Delusionify MVP.

## 📂 Folder Structure

```
templates/
├── supercars/              (5 luxury car images)
├── yachts/                 (5 yacht images)
├── helicopters/            (5 helicopter images)
├── private_jets/           (5 jet cabin images)
├── mansions/               (5 mansion interior images)
├── pools/                  (5 resort pool images)
├── infinity_pools/         (5 infinity pool images)
├── 5star_hotels/           (5 hotel room images)
├── beaches/                (5 beach images)
├── mountains/              (5 mountain landscape images)
├── villas/                 (5 villa images)
├── penthouse_apartments/   (5 penthouse images)
├── nightclubs/             (5 nightclub images)
├── casinos/                (5 casino images)
├── restaurants/            (5 fine dining images)
├── spas/                   (5 spa images)
├── fashion_shows/          (5 fashion event images)
├── luxury_car_interiors/   (5 car cabin images)
├── exotic_locations/       (5 iconic destination images)
├── famous_landmarks/       (5 landmark images)
├── private_islands/        (5 island images)
├── ski_resorts/            (5 ski lodge images)
├── wine_cellars/           (5 winery images)
├── art_galleries/          (5 gallery images)
├── TEMPLATE_STRUCTURE.md   (Full structure & details)
├── IMAGE_SOURCING_GUIDE.md (How to source images)
└── README.md               (This file)
```

## 📋 Total Images Needed

**24 categories × 5 images = 115 images**

## 🎨 Image Specifications

Each image should be:
- **Format:** JPG (optimized)
- **Size:** <2MB file size
- **Resolution:** 1920×1080px minimum
- **Quality:** Professional stock photography level
- **Style:** Aspirational, high-end, cinematic
- **Composition:** Clear space for face insertion

## 📸 How to Source Images

See **IMAGE_SOURCING_GUIDE.md** for:
- Specific image ideas per category
- Where to find images (free & paid sources)
- Composition guidelines
- Quality checklist
- Cost estimation

## 🗂️ Image File Naming Convention

```
category_name_1.jpg
category_name_2.jpg
category_name_3.jpg
category_name_4.jpg
category_name_5.jpg
```

Examples:
```
supercars_1.jpg              (Lamborghini Aventador)
supercars_2.jpg              (Ferrari 488)
yachts_1.jpg                 (Superyacht deck)
beaches_1.jpg                (Private beach cove)
```

## 💾 Uploading to Supabase

1. Create `templates` bucket in Supabase Storage
2. Create folders matching category names
3. Upload 5 JPG images to each folder
4. Verify files are public

## 🔗 Database Integration

See **TEMPLATES_INTEGRATION_GUIDE.md** for:
- SQL to create `templates` table
- How to seed database with images
- Updated component code
- Testing procedures

## 📊 Template Categories (Alphabetical)

1. **5-Star Hotels** - Luxury hotel rooms & amenities
2. **Art Galleries** - Museums, galleries, art spaces
3. **Beaches** - Private beach paradises
4. **Casinos** - Luxury casinos & gaming rooms
5. **Exotic Locations** - Iconic world destinations
6. **Famous Landmarks** - World-famous sites
7. **Fashion Shows** - Fashion events & red carpets
8. **Helicopters** - Helicopter interiors & views
9. **Infinity Pools** - Zero-edge luxury pools
10. **Luxury Car Interiors** - Premium car cabins
11. **Mansions** - Grand estate homes
12. **Mountains** - Alpine luxury settings
13. **Nightclubs** - VIP nightclub settings
14. **Penthouse Apartments** - High-rise luxury condos
15. **Private Islands** - Island retreats
16. **Private Jets** - Jet cabin interiors
17. **Pools** - Resort & home pools
18. **Restaurants** - Fine dining establishments
19. **Ski Resorts** - Alpine luxury lodges
20. **Spas & Wellness** - Luxury spa facilities
21. **Supercars** - Ultra-luxury vehicles
22. **Villas** - Exclusive private villas
23. **Wine Cellars** - Wineries & wine tastings
24. **Yachts** - Mega-yacht experiences

## 🚀 How Templates Are Used

### User Flow:
1. User uploads selfie
2. InsightFace extracts face embedding
3. User browses 24 categories
4. User selects one of 115 templates
5. FLUX generates image with user's face in that setting
6. Result: Photorealistic user in luxury scenario

### Example:
- **Template:** Ferrari in Monaco garage
- **User's face:** Extracted and preserved
- **Output:** User sitting in that Ferrari, photo-realistic
- **Quality:** Looks like professional lifestyle photography

## 📖 Documentation Files

- **TEMPLATE_STRUCTURE.md** - Complete category breakdown with ideas
- **IMAGE_SOURCING_GUIDE.md** - Where & how to find images
- **TEMPLATES_INTEGRATION_GUIDE.md** (in parent) - Technical setup

## ✅ Quick Checklist

Before uploading images:
- [ ] All 115 images sourced
- [ ] All JPGs optimized to <2MB
- [ ] All images 1920×1080px or larger
- [ ] File names follow convention
- [ ] Quality checked (professional, aspirational)
- [ ] Placed in correct category folders

After uploading to Supabase:
- [ ] Storage bucket created (`templates`)
- [ ] Category folders created
- [ ] All 115 images uploaded
- [ ] Public URLs verified working
- [ ] Database table created
- [ ] Template records seeded (115 total)
- [ ] TemplateSelector component updated

## 🎯 Success Criteria

- ✅ All 24 categories visible in UI
- ✅ All 115 templates load without errors
- ✅ Images display quickly (<2 sec load)
- ✅ Template selection triggers generation
- ✅ FLUX receives correct template prompt
- ✅ Generated images look natural

## 📞 Need Help?

Refer to documentation files:
1. **Sourcing images?** → IMAGE_SOURCING_GUIDE.md
2. **Technical setup?** → TEMPLATES_INTEGRATION_GUIDE.md
3. **Category details?** → TEMPLATE_STRUCTURE.md

---

**Status:** ✅ Folder structure ready, waiting for images!

**Next step:** Source 115 images and upload to Supabase Storage.
