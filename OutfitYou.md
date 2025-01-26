<p align="center"><img src="https://gitea.matheusplinta.com/mfplinta/Image-Hosting/raw/branch/main/Logo-Light-w-background.svg" alt="Logo in white mode" width="400"></p>
<p align="center"><img src="https://gitea.matheusplinta.com/mfplinta/Image-Hosting/raw/branch/main/Logo-Dark-w-background.svg" alt="Logo in dark mode" width="400"></p>

## Pitch

- Have you ever bought a shirt that did not match with those pants you had lying around in your closet?
- Have you ever been too bothered to go to a mall but still wanted to buy those beautiful jeans?

<aside>

Your burdens are over, meet OutfitYou!

</aside>

OutfitYou uses your phone camera to let you try on clothes without ever leaving your home. With the power of AI and a mirror, this innovative application lets you try thousands of pieces of clothing from the brands you know and love, and will make your shopping spree more about looking flashy than having an attack of remorse.

**But this is what fitting rooms are for, right?**

I will admit, fitting rooms are great, if you disconsider:

- Waiting for a store attendant
- Dealing with hangers
- Trying that flashy sweater with those pants forgotten at home
- Hauling 10 different pieces of clothing

Come experience the power of a shopping mall at the reach of your fingers!

## Background of idea

I originally had this idea at the beginning of the pandemic when people could not leave their homes to shop like they used to, but could not bring myself to finish its implementation. Nowadays, some companies started experimenting with the technology of virtual try-ons, such as Amazon. Still, I believe this idea is actual and offers a few remarkable advantages compared to competition, which are covered in the next section.

## Summary of features

- A streamlined technology that can be implemented either via a dedicated phone app or an applet that can be integrated in existing companies’ websites. This means little-or-no change to a clothing companies’ backend to integrate our application.
- A revenue system based on sale commissions rather than a monthly service fee.
- Very little burden for retailers to add new pieces of clothing to our platform, requiring only pictures and dimension information for each piece, which in most cases is already catalogued.

## Possible Architectures

- Main backend (AWS hosting) will serve:
    - 3D/2D models of clothing articles
    - Session management (access tokens and such)
- Inference backend (AWS hosting) will serve:
    - Camera feed inference for low-powered or unsupported devices and platforms
    - Conversion of clothing information from retailers to a format that can be used by the end application
- Technologies to use:
    - OpenPose - camera feed pose information to fit the clothes to
    - AUV-NET - modeling of clothes from images to usable 3D models
    - Python, C#, or Java - robust backend languages to handle high concurrency
    - React - frontend for landing webpage and potentially for the applet

## Considerations

While handling privacy will be an issue if this idea is scaled to a global level, most of the inference nowadays can be done in-device. Almost, if not all, new phones are being launched with inference acceleration commonly coined as NPU (Neural Processing Unit), and this increases the feasibility of our proposal.

The most demanding inference will be done in our backend, which is the generation of the 3D models and does not involve user data. The **sensitive**, but low-power inference can be delegated to the customer devices, and will involve only pose identification.

Also, it is more and more recurrent for people to have network-connected cameras with cloud access inside their own homes, and while there have been publicized security fiascos ([Eufy](https://www.theverge.com/23573362/anker-eufy-security-camera-answers-encryption), [Ring](https://www.eff.org/deeplinks/2022/07/ring-reveals-they-give-videos-police-without-user-consent-or-warrant)), they can be avoided with careful planning, just like with our application.