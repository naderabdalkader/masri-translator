# مترجم إنجليزي مصري

موقع ثابت (ملف واحد `index.html`) بيترجم من الإنجليزي للهجة المصرية، والعكس.
الترجمة بتحصل من المتصفح على طول عن طريق APIs مجانية (Google Translate وبعده
MyMemory)، وبعدها الكلام بيتحول من فصحى لمصري. مفيش سيرفر ومفيش build.

## الرفع على GitHub Pages

1. اعمل repo جديد على GitHub (مثلاً `masri-translator`).
2. ارفع `index.html` ده في جذر الـ repo (root).
3. من إعدادات الـ repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**، واختار branch `main` وفولدر `/ (root)`.
4. الموقع هيبقى على `https://<username>.github.io/<repo>/`.

السجل بيتحفظ في `localStorage` بتاع المتصفح، فكل واحد بيشوف ترجماته هو بس.
