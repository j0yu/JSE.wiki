JSE is made up of the following

- **1 JSE Maya Manager**, then followed by...
    - one or more **JSE**s, each containing...
        - **1 main window** containing **1 master pane layout**, 
        
          the master pane layout will hold either...
            - a **pane**, or 
            - a **pane layout**, which  will hold either...
                - a **pane**, or 
                - more children **pane layout**s, and on and on for more and more splits...

Let's break down what I mean by each.

## JSE Maya instance

**Rule**
- Only **1** permitted **per each Maya session**, at any time

**Purpose**: Manage the multiple **JSE**s
- **Syncronise** all script editors contents
- **Loading saved JSE windows** when JSE is launched, if any
- **Saving JSE windows** when Maya shuts down
- Contain and edit **global default settings** for all JSE should they need to reset their settings