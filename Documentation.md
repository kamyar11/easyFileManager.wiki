This page documents and explains public properties of easiFileManager classes and Interfaces;

**Classes:**
 1. [easyFileManager](#easifilemanager)

**Interfaces:**
 1. [File_action_event_listener](#File_action_event_listener)
 2. [File_item_evens_listener](#File_item_evens_listener)
 3. [FileManager_states_listener](#FileManager_states_listener)
 4. [Option_item_events_listener](#Option_item_events_listener)

## easiFileManager
 _easiFileManager extends Fragment_

**Properties:**

* public String SDCARD_Path:

    The sdcard path of the OS; The default value is "/sdcard".
* public static final int MODE_SINGLE_FILE_SELECTION=1001;

    
* public static final int MODE_REGULAR_FILE_MANAGMENT =1002;
* public static final String OPTION_DELETE_ID="DEL";
* public static final String OPTION_COPY_ID="CPY";
* public static final String OPTION_MOVE_ID="MV";
* public static final String OPTION_SHARE_ID="SHARE";
* public static final String OPTION_PASTE_ID="PASTE";
* public static final String OPTION_NEW_FOLDER_ID="NEW_FOLDER";
* public static final String OPTION_NEW_FILE_ID="NEW_FILE";
* public static final int STATE_BROWSING_DIRS_TO_SELECT_COPY_OR_CUT_DESTINATION=1;
* public static final int STATE_BROWSING_DIRS=0;
* public int state=0;
* public boolean FileManager_is_ready=false;
* public List<String> allowed_file_extentions_list=new ArrayList<>();
* public List<String> excluded_file_extentions_list=new ArrayList<>();
* public List<String> allowed_folder_extentions_list=new ArrayList<>();
* public List<String> excluded_folder_extentions_list=new ArrayList<>();


**Methods:**

## File_action_event_listener
**Methods:**

## File_item_evens_listener
**Methods:**

## FileManager_states_listener
**Methods:**

## Option_item_events_listener
**Methods:**
