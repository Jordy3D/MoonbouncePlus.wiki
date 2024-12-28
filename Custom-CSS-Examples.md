Below are some examples of custom CSS that may enhance or improve your experience in Moonbounce!  
Please feel free to create an Issue for other useful CSS you make or come across!

## Compact Item Drop Notifications

This severely shrinks down the item drop notifications, and make them follow the system theme.

![image](https://github.com/user-attachments/assets/a8d75191-f4c4-4af1-8848-3b265c03ea35)

```css
/* Compact Drops */

#pickup-notification-container {
    --image-size: 25px;
    --gap-size: 5px;
    --pickup-width: 300px;
    --border-radius: 0px;
  
    > div {      
      > div {      
        background: var(--background-color);
        color: var(--text-color);
        border: 2px solid var(--text-color);
        border-radius: var(--border-radius);
        
        padding: var(--gap-size);
        gap: var(--gap-size);
        min-height: unset;
        width: var(--pickup-width);
      
        opacity: 1;
        
        >div {
          padding: 0;
          background: none;
        }
      }
    }

    div[class*="_image_"] {
        width: var(--image-size);
        height: var(--image-size);
    }
 
    div:has(>div[class*="_title_"]) { padding: 0px; }
    div[class*="_title_"] { color: inherit; }
    div[class*="_title_"] + div { display: none; }
}
```