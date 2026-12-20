மனித உடல் உறுப்புகள் – Blogger 3D கற்றல் திட்டம்

கோப்புகள்:
- index.html : முழு இணைய பயன்பாட்டு மூலக் குறியீடு
- models/ : உங்கள் உரிமம் பெற்ற .glb 3D உறுப்புக் கோப்புகளை இங்கே வைக்கவும்

முக்கிய குறிப்பு:
தற்போதைய index.html-ல் Three.js மூலம் இயங்கும் 3D முன்னோட்ட வடிவங்கள் உள்ளன. இவை மருத்துவத் துல்லியமான / மனித உடற்கூறு உண்மைத்தன்மை கொண்ட GLB மாதிரிகள் அல்ல.
உண்மையான உயர் தரமான உடற்கூறு மாதிரிகளுக்காக உரிமம் அனுமதிக்கும் GLB கோப்புகளைப் பெற்று models/ கோப்புறையில் சேர்க்க வேண்டும்.

GLB கோப்புகளைச் சேர்ப்பது:
1. models/ கோப்புறையில் heart.glb, lungs.glb போன்ற கோப்புகளை வைக்கவும்.
2. index.html-ல் MODEL_FILES என்ற வரியைத் தேடவும்.
3. உதாரணம்:
   const MODEL_FILES={heart:'models/heart.glb',lungs:'models/lungs.glb',...};
4. கோப்புகளை GitHub repository-க்கு upload செய்யவும். GitHub Pages-ல் வெளியிடவும்.

Blogger-ல் பயன்படுத்துவது:
1. GitHub repository-யில் index.html மற்றும் models கோப்புறையை upload செய்யவும்.
2. Settings > Pages மூலம் GitHub Pages-ஐ இயக்கவும்.
3. வெளியிடப்பட்ட Pages URL-ஐ திறந்து சோதிக்கவும்.
4. Blogger > Pages > New Page அல்லது Layout > Add a Gadget > HTML/JavaScript செல்லவும்.
5. கீழே உள்ள embed code-ஐ ஒட்டவும்; YOUR-GITHUB-PAGES-URL-ஐ உங்கள் உண்மையான Pages URL-ஆல் மாற்றவும்.

<iframe src="https://YOUR-GITHUB-PAGES-URL/" width="100%" height="850" style="border:0;border-radius:12px;" loading="lazy" allowfullscreen></iframe>

இந்த திட்டம் Three.js நூலகத்தை CDN வழியாகப் பயன்படுத்துகிறது; இணைய இணைப்பு தேவை.
