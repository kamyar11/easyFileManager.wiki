## Adding the FileManager

the FileManager is a fragment that can be integrated inside of Activity;

there are two main modes of file managment:

1. MODE_SINGLE_FILE_SELECTION:

   This mode allows the user to browse through files and folders and select the desired file or folder. by clicking, or long-clicking on each file or folder FileItem_onClickListener or FileItem_onLongClickListener would get called accordingly with the file clicked on passed as an argument and the developer can decide what happens to the file;

   This mode is good if you wanna let the user just select a single file or folder and complicated file operations isn't in mind;

implementation example:

```

public class MainActivity extends AppCompatActivity implements FileManager_states_listener {
    private easyFileManager easyfilemanager = null;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        try {
            easyfilemanager = new easyFileManager(this,"/sdcard",easyFileManager.MODE_SINGLE_FILE_SELECTION, this);
        } catch (Exception e) {
            e.printStackTrace();
        }
        if(easyfilemanager!=null) {
            FragmentTransaction tr = getSupportFragmentManager().beginTransaction();
            tr.add(R.id.your_filemanager_fragment_view, easyfilemanager);
            tr.commit();
            easyfilemanager.add_on_FileItem_EventListener(new File_item_evens_listener() {
                @Override
                public void FileItem_onLongClickListener(File file) {
                    //decide what happens
                    Toast.makeText(getApplicationContext(),"the following "+(file.isFile()==true?"file":"folder")+" has been clicked on:\r\n"+file.getPath(),Toast.LENGTH_SHORT).show();
                }
                @Override
                public void FileItem_onClickListener(File file) {
                    //decide what happens
                    Toast.makeText(getApplicationContext(),"the following "+(file.isFile()==true?"file":"folder")+" has been clicked on:\r\n"+file.getPath(),Toast.LENGTH_SHORT).show();
                    if(easyFileManager.getFileType(file).contains("image"))efm.show_pic(file);
                }
            });
        }
    }
    @Override
    public void onFile_Manager_Ready(easyFileManager fileManager) {

    }
}

```

2. MODE_REGULAR_FILE_MANAGMENT;

   This mode allows the user to browse through files and folders and allows multiple files and folders to be selected;
   A list of selected files and folders can be accuired by calling get_selected_Files_list() on the easyFileManager instance;

   This mode has an options bar which allows the developer to define new file operations to be performed when they are clicked on;

implementation example:

```
public class MainActivity extends AppCompatActivity implements FileManager_states_listener {
    private easyFileManager easyfilemanager = null;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        try {
            easyfilemanager = new easyFileManager(this,"/sdcard",easyFileManager.MODE_SINGLE_FILE_SELECTION, this);
        } catch (Exception e) {
            e.printStackTrace();
        }
        if(easyfilemanager !=null) {
            FragmentTransaction tr = getSupportFragmentManager().beginTransaction();
            tr.add(R.id.linear, easyfilemanager);
            tr.commit();
        }
    }
    @Override
    public void onFile_Manager_Ready(easyFileManager fileManager) {

    }
}

```

