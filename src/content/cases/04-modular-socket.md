---
order: 4
title: "Integration of Conventional Prosthetic Components into Digital Prosthetics"
eyebrow: "Case 04 / Component integration"
level: "Upper-limb prostheses with external elbow joints"
context: "Two prostheses for sports and cosmetic use, sharing a digitally designed and 3D-printed structure."
challenge: "Integrate conventional external elbow joints while limiting bulk and protecting fragile residual-limb tissue."
approach: "Compact forearm shells, adjustable suspension, and structural reinforcements were designed around the joint bars."
validation:
  status: "DELIVERY FITTING COMPLETED"
  summary: "The patient donned the prosthesis independently and reported no discomfort during approximately 30 minutes of testing."
tags:
  - External elbow joints
  - TPU-GF30
  - Adjustable suspension
  - Digital component integration
  - Fitting assessment
narrative: true
stages:
  - id: "scan"
    title: "Scanning"
    icon: "scan"
    media:
      - type: "model3d"
        role: "standard"
        aspect: "square"
        embedUrl: "case4-viewer?mode=scan"
        poster: "media/case4/case4-scan-preview.webp"
        alt: "Blue 3D scan of the residual limb, isolated from the assembly."
        caption: "EliScan · interactive model"
      - type: "youtube"
        role: "standard"
        aspect: "wide"
        youtubeId: "_Zt3AViw1pw"
        poster: "media/case4/youtube-_Zt3AViw1pw.jpg"
        alt: "Video poster showing the residual-limb scanning process."
        caption: "Scan capture"

  - id: "modelling"
    title: "Digital modelling / assembly"
    icon: "cad"
    media:
      - type: "model3d"
        role: "standard"
        aspect: "portrait"
        objectFit: "contain"
        embedUrl: "case4-viewer?mode=assembly"
        poster: "media/case4/case4-model-preview.webp"
        alt: "CAD preview of the modular prosthetic socket and forearm assembly."
        caption: "Interactive assembly · four layers"
      - type: "carousel"
        role: "standard"
        aspect: "landscape"
        caption: "Prototype photo series"
        autoplayMs: 3500
        slides:
          - src: "media/case4/case4-photo-2.webp"
            alt: "Black prosthetic socket and terminal-device assembly, front view."
            caption: "Prototype · view 1 / 7"
          - src: "media/case4/case4-photo-3.webp"
            alt: "Black prosthetic socket and terminal-device assembly, side view."
            caption: "Prototype · view 2 / 7"
          - src: "media/case4/case4-photo-4.webp"
            alt: "Close view of the black socket and metal hinge."
            caption: "Prototype · view 3 / 7"
          - src: "media/case4/case4-photo-5.webp"
            alt: "Light-coloured socket and cosmetic hand, front view."
            caption: "Prototype · view 4 / 7"
          - src: "media/case4/case4-photo-6.webp"
            alt: "Light-coloured prosthesis with cosmetic hand, oblique view."
            caption: "Prototype · view 5 / 7"
          - src: "media/case4/case4-photo-7.webp"
            alt: "Light-coloured socket assembly shown from the side."
            caption: "Prototype · view 6 / 7"
          - src: "media/case4/case4-photo-8.webp"
            alt: "Light-coloured socket assembly and cosmetic hand, front view."
            caption: "Prototype · view 7 / 7"
      - type: "youtube"
        role: "standard"
        aspect: "wide"
        youtubeId: "mrUG_XuF-to"
        poster: "media/case4/youtube-mrUG_XuF-to.jpg"
        alt: "Video poster showing handling of the light-coloured prosthetic assembly."
        caption: "Assembly demonstration"

  - id: "demonstration"
    title: "Functional demonstrations"
    icon: "test"
    media:
      - type: "youtube"
        role: "standard"
        aspect: "wide"
        youtubeId: "VubS6JvI5Lk"
        poster: "media/case4/youtube-VubS6JvI5Lk.jpg"
        alt: "Video poster showing a person wearing the dark prosthetic prototype."
        caption: "Prototype demonstration 01"
      - type: "youtube"
        role: "standard"
        aspect: "wide"
        youtubeId: "B23AQ0OuYdw"
        poster: "media/case4/youtube-B23AQ0OuYdw.jpg"
        alt: "Video poster showing a person wearing the light-coloured prosthetic prototype."
        caption: "Prototype demonstration 02"
---

The main engineering challenge of this project was to seamlessly integrate components intended for traditional lamination into a digitally designed and 3D-printed prosthesis while maintaining a cohesive appearance.

The patient required two prostheses: one for sports and one for cosmetic use. Both shared the same basic design, differing only in colour and the method of attaching the terminal devices to the forearm section.

At the patient's request, both prostheses incorporated [Ottobock 16X4](https://www.ottobock.com/en-us/b2b-product/16X4?utm_source=chatgpt.com) external elbow joint bars. This preference was due to pain at the distal end of the residual limb and increased skin fragility caused by post-burn skin atrophy. The use of external elbow joints allowed loads to be transferred through the metal bars to the upper-arm socket, reducing the load on the soft tissues of the residual limb.

Although these issues could potentially have been addressed with a more compact design without external joints, I based my approach on the patient's preferences and previous experience with prostheses.

I identified the patient's main clinical and functional challenges and defined the design objectives accordingly:

- The patient's other hand had also been injured. The middle, ring and little fingers, as well as the two distal phalanges of the index finger, had been amputated. This limited his grip, particularly when handling larger objects, making it difficult to securely hold the prosthesis during donning and doffing.
- Secure suspension was particularly important to the patient, given his previous experience with prostheses and lifting heavy weights at the gym.
- From an engineering perspective, my objective was to integrate the joint components with minimal increase in the overall dimensions of the prosthesis.

Based on these requirements, I selected TPU-GF30 for the outer socket due to its combination of strength, stiffness, impact resistance and low susceptibility to brittle failure. At the same time, the material retained sufficient flexibility to allow adjustable suspension. Particular attention was paid to print orientation, the number of perimeters and infill density, as these parameters significantly affect the mechanical properties of the printed part. For the inner socket, I used the softest available TPU, with a hardness of 75 Shore A.

A longitudinal through-opening was incorporated into the forearm section, allowing the patient to grip the prosthesis more securely with his other hand during donning and doffing. The geometry of the opening also served a structural purpose by forming additional reinforcing ribs. This was particularly important when using a relatively flexible material in a design with two separate lateral joints.

Secure suspension was achieved through a close fit around the upper arm, just above the humeral epicondyles. To prevent excessive compression, a Velcro strap was integrated into the design, allowing the patient to independently adjust the tightness of the socket.

Additional openings were incorporated into the outer socket over the epicondyles and along the posterior aspect of the upper arm. Combined with the flexibility of the material, these features were intended to reduce excessive circumferential compression and local pressure over bony prominences while maintaining secure suspension.

To minimise bulk, the outer surface of the forearm shell was designed to sit almost flush with the outer surfaces of the distal joint bars. Longitudinal reinforcements were incorporated into the external design to compensate for the reduced wall thickness in these areas. Together, these solutions allowed the forearm section to remain compact despite the integration of additional joint components.

At the delivery appointment, the patient was able to don the prosthesis independently using a supporting surface. During approximately 30 minutes of wear and functional testing, he reported no discomfort, rubbing or excessive pressure, even with tight socket suspension. Skin inspection after removing the prosthesis revealed no signs of excessive compression, blanching, redness, swelling or other tissue damage.

One of the advantages of digital modelling in such cases is the ability to precisely align both lateral joints along a common axis and control their position relative to anatomical landmarks before fabrication.

I had previously developed an alternative prosthetic design for the same patient using [Steeper external elbow joints](https://www.steepergroup.com/prosthetics/upper-limb-prosthetics/wrists/elbow-units/?utm_source=chatgpt.com). Despite the relatively bulky components, I was able to integrate them into the prosthesis while maintaining a cohesive appearance and minimising how far the mechanism extended beyond its external contour. However, given the patient's requirements for mechanical reliability and ease of operation, the Ottobock joints were ultimately selected.
