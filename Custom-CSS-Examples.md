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

## Disable Text Selection when Dragging the Window

Stops the chat window from triggering text-selection when it bumps up against the sides of the page or you move too quickly.  
This also stops elements of the page being selected in the same scenarios.  
Selecting text in the message input, or selecting sent message text still functions as expected.

| Before | After |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/a915a272-564b-44bf-9151-b15c275d07f9" alt="chrome_xoYJtAD8gQ" width="300"> | <img src="https://github.com/user-attachments/assets/70f55456-3708-4cd2-a48d-f4059d989101" alt="chrome_swuBJWot4a" width="300"> |


```css
/* Disable Text Selection on Drag */

div[data-testid="moonbounce.extension.controlbox"] {
  div:not(.message) {
    &:active >* {
      user-select: none;
    }
  }
  
  .message-content * {
    user-select: text !important;
  }
}
```