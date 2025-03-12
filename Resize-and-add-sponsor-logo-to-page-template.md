## Prerequisites

1. High resolution files from sponsors. We usually ask for an `.svg` and `.png`, so we can check if we accidentally distort the `.svg` during the resize process

2. Handy design tool. We usually use Figma and instructions will assume you do too. But if you don't have access, look for a tool which:
    - Can work with the highest resolution logo file type.
      Sometimes sponsors give you small `.png` files along with the scalable `.svg`. Not all basic tools will accept `.svg`
    - Lets you **crop and resize** the logo
    - Can export file as transparent `.png`

## How to prepare logo

1. Import sponsor's logo into Figma. If you have access to our Figma files, we usually do this in [NZTR Editable social Figma](https://www.figma.com/design/smzcaxQgaTVf7gcOJPv2V6/NZ-Tech-Rally---Editable-social-assets?node-id=1002-91&t=rvzTyWSRAJ2aOn5R-0)

2. Crop space around the logo itself down as much as possible. Leave 1px gap between edge of the cropped logo, and edge of the frame. Sometimes the logo has fuzzy edges that need that extra 1px to retrain its curve/shape.

    ![image](https://github.com/user-attachments/assets/ecbcab3e-8cfc-415b-849f-8c59f44750dd)
    
    Note: This animation gif instruction below loops twice.
    
    ![2025-03-12_22-15-04 (2)](https://github.com/user-attachments/assets/eb815ce0-5c6f-4192-8fc6-22b274add099)

3. Resize logo's frame to the size which depends on their sponsorship level. Ensure it's a scaled resize; do not stretch the logo.
    - Platinum: 110px max height
    - Gold: 80px max height
    - Silver: 50px max height

    ![image](https://github.com/user-attachments/assets/5b124472-2a58-4f04-9035-c3f7f394fe03)

    Note: Line the logo frame up with other sponsors to check the alignment, and scale the logo up/down until it looks even with other logo in the same sponsorship level. Some logo have thinner/thicker typeface or weird shape. So even if they're technically the same size as other logo, they may look a lot smaller or larger.

    ![image](https://github.com/user-attachments/assets/bd12afe7-075e-4df7-81ae-445d4becade4)
  
4. Name the frame `SPONSORNAME-LOGO`. (Prefer all lowercase asset naming)

    ![image](https://github.com/user-attachments/assets/c133c3cd-8d7d-40cb-83d5-675ae4ec54b1)

5. Select 2x resolution, and export the frame as `.png`. This will help keep the logo looking crisp when loaded on hi-res phones.

    ![image](https://github.com/user-attachments/assets/738d4f24-44d9-46c2-af4b-e9f04b44a0bd)


## How to update the website

1. Add prepared `.png` logo to `src/assets/images/sponsors/` directory

2. In `src/_includes/partials/schema.njk`, replace the last line with sponsor's schema:
  ```diff
  - }
  + },
  + {
  +   "@type": "Organization",
  +   "name": "SPONSOR_NAME",
  +   "url": "SPONSOR_URL"
  + }
  ```

3. In `src/_includes/partials/sponsors.njk`, add sponsor's logo link at the end of that sponsorship level's row
  ```njk
    <li class="sponsor-list-item">
      <a class="sponsor-list-item-link" rel="external" href="SPONSOR_URL">
        <img src="{{ '/assets/images/sponsors/SPONSORNAME-LOGO.png' | url }}" alt="SPONSOR_NAME" />
      </a>
    </li>
  ```