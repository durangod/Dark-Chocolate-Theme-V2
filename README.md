# Dark-Chocolate-Theme-V2
This is a dark chocolate theme use for OWA Open Web Analytics
Important - you must have OWA 2.0.0 or higher installed to use this theme. Due to the massive changes made by OWA in their software version 2.0.0, this theme will not work on any OWA install that is less than 2.0.0

Theme has Dark and light browns, other misc colors as needed for links and necessities. It is css mod only at this time. We do not have custom icons at this time. If you suffer from eye burn looking at white pages of the default OWA theme, then this dark version is a good option.

Installation: To install this theme you simple upload the theme folder and contents to your domain where you want the folder to exist. I recommend that you place this theme folder one level up from your OWA software install. This will prevent the theme folders from being over written or destroyed during a OWA update or install.

Once you have the folder where you want it then go to your OWA domain location and go to modules/base/templates/head.php and copy the following code into the head section.  This is the ONLY core file that is edited for used of this theme, all other core files are NOT changed.

IMPORTANT!! code must be copied to a specific place in the head section. It must be copied AFTER the default css files are loaded. This will allow our css file values to be present and loaded.

Here is a visual example using the OWA 2.0.0 version header

This is what the head.php file contains in the header BEFORE our link code is inserted.

`<?php /** @var \OWA\Core\ViewScope $view */ ?>`

`<!-- HEAD Elements -->`

`<?php`

    `/*`
    
    ` * Added to a phone's Home Screen, OWA opens as an app: full screen, with`
    
    ` * its own name and icon (public/base/i/manifest.json). iOS reads the`
    
    ` * apple-* tags; the manifest serves everything else.`
    
    ` *`
    
    ` * The manifest from the public URL, never OWA_ASSETS_URL: its start_url`
    
    ` * and scope resolve against its own URL and must be OWA's origin.`
    
    ` */`
`?>`

`<link rel="manifest" href="<?php $view->out( rtrim( (string) \OWA\Core\CoreAPI::getSetting( 'base', 'public_url' ), '/' ) . '/public/base/i/manifest.json' ); ?>">`

`<link rel="apple-touch-icon" href="<?php $view->out( $view->makeImageLink( 'base/i/owa-app-icon-180.png' ) ); ?>">`

`<meta name="mobile-web-app-capable" content="yes">`

`<meta name="apple-mobile-web-app-capable" content="yes">`

`<meta name="apple-mobile-web-app-title" content="OWA">`

`<meta name="apple-mobile-web-app-status-bar-style" content="default">`

`<meta name="theme-color" content="#ffffff">`

`<?php if(!empty($view->css)): ?>`

`<?php foreach ($view->css as $cssfile): ?>`

`<LINK REL=StyleSheet HREF="<?php $view->out( $cssfile['url'] );?>" TYPE="text/css">`

`<?php endforeach; ?>`

`<?php endif;?>`


Notice above that the default OWA css files load, BELOW that section is where you want to copy our theme code in the example below. I have my OWA installed in example.com/analytics/owa_analytics/ . I install the custom theme in example.com/analytics/custom_css/dark_chocolate_2_0_0 which is one level above OWA (a good place for it) to keep it separated from the OWA install. 

Now we copy and paste the link code AFTER the OWA code above. 

Copy and paste the following code:

`<!-- OWA dark_chocolate_2_0_0 custom theme by david livingston -->`

`<!-- mod by dave  -->`

`<!-- loading custom css files -->`

`<!-- this must remain here AFTER the OWA core css files are loaded -->`

`<link rel="stylesheet" href="https://example.com/analytics/custom_css/dark_chocolate_2_0_0/owa_custom.css" media="screen, projection, tv">`

`<link rel="stylesheet" href="https://example.com/analytics/custom_css/dark_chocolate_2_0_0/owa_report_custom.css" media="screen, projection, tv">`

`<link rel="stylesheet" href="https://example.com/analytics/custom_css/dark_chocolate_2_0_0/owa_reporting_css_combined_custom.css" media="screen, projection, tv">`

`<!-- EMD mod by dave  -->` 

`<!-- end OWA dark chocolate 2_0_0 custom theme code -->`

`Then refresh your OWA site (you may have to press ctrl-F5 on windows to get a fresh site copy from the server).`

`Done! You should see the new theme.`

There are elements on some of the pages that i could not change via css (such as preformed chart content) as they were non editable or they were created dynamically via JS and we do not edit core JS files EVER!

Enjoy!  Dave :]


In case you would like the list, here are all the colors used in the theme.

colors used 25 

 [code,    official color name,    what i call it] 

 #222121   - Eye Patch             - dark grey black

 #462c0d   - brown study           - dark choc brown 

 #663c1c   - cassiterite brown     - mid choc brown 

 #51190d   - earth brown           - dark brown 

 #7e4708   - dried mustard         - darker yellow brown 

 #653b09   - philippine bronze     - lighter yellow brown

 #773c0d   - russet                - orange brown 

 #ffffff   - white                 - N/A 

 #000000   - black                 - N/A 

 #ccd01a   - sun flooded woods     - yellow 

 #cb6415   - brusque brown         - brite brown 

 #3a3e3b   - dead sea mud          - grey 

 #df8d31   - soft pumpkin          - yellow brown 

 #b70d0d   - thick red             - brite red 

 #ef8608   - elden ring orange     - very brite brown 

 #76400f   - saddlebrown           - main brown 

 #3e230a   - medium roast          - medium brown 

 #e86920   - iron orange           - offseet brite brown 
 
 #ea6104   - shu red aka shu-iro   - red orange brown 

 #72cb79   - snow pea              - light green  

 #58361a   - bock                  - brownish grey 

 #33cc5e   - limegreen             - brite green 

 #f0f51a   - lazer lemon           - brite yellow  

 #b45309   - mango tango           - button brown  

 #92400e   - korichnewyi brown     - button hover brown 
