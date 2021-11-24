## Purpose

This code provides event selection for the cross section pipeline, as well as for other analyses and studies. Will add more later

## Use
<details>
<summary>How to execute code; description of arguments.</summary>


   * Once `sidebands.C` is compiled one can execute it along with 1 to 3 additional arguments described below.

     <details><summary>Description of arguments</summary>

       | arguments | description |
       | --- | --- |
       |`<config filename>`| <ul><li>The name of the main JSON file (not including `.json`) used to<br /> configure the parameters relevant to the codes' execution</li></ul> |
       |`<prescale>`| <ul><li>Represents the number of events skipped between retrieved<br />events in a playlist.</li><li>Used to allow the code to run over a fraction of the total events,<br />which is useful during development and testing.</li><li>Set to `1` for a comprehensive treatment of the events in a playlist.</li><li>If no `<prescale>` is provided then a value will be extracted from<br />the main configuration file.</li></ul> |
       |`<div>`| <ul><li>Usually left blank.</li><li>Represents the path to an alternative output directory.</li><li>Default is the current directory.</li></ul> |

     </details>

   * Execute the code via
     <details><summary>If both `sidebands` and the main configuration file are in the `make_hists` directory</summary>

      1. Enter the `make_hists` directory.

      2. Execute `./sidebands <config filename> <prescale> <dir>`
      </details>

      <details><summary>If the main configuration file is not in `make_hists` but `sidebands` is</summary> 

      1. Enter the directory containing the main configuration file.

      2. Execute `<path/to/parent/directory>/sidebands <config filename> <prescale> <div>`

         Some examples of `<path/to/parent/directory>/sidebands` are given in the table below.

           | description of location | possible `<path/to/parent/directory>/sidebands` |
           | --- | --- |
           | <ul><li>The main configuration file is within the user specific directory `smg` within `make_hists`.</li><li>`pwd` gives `<path/to/parent/directory>/CCQENu/make_hists/smg`</li></ul> | `../sidebands` |
           | <ul><li>The main configuration file is in `make_hists`'s parent directory `CCQENu`.</li><li>`pwd` gives `<path/to/parent/directory>/CCQENu`</li></ul> | `make_hists/sidebands` |

      </details>
</details>

## General Operational Description
<details>
<summary>Initialization</summary>

1. Retrieve from **arguments**:

   1. name of main configuration file and open.
   2. prescale value from arguments or configuration file.
   3. the output directory, if applicable.

      ---
      <details><summary>Relevant sidebands code</summary>

      In `CCQENu/make_hists/sidebands.C` ([[link|https://github.com/MinervaExpt/CCQENu/blob/main/make_hists/sidebands.C#L244-L262]]):
      ```C++
        std::string pl = "5A";
        if (argc > 1){
          pl = std::string(argv[1]);
        }
        else{
          std::cout << " arguments are:\n loop <config> [<prescale from config file>] " << std::endl;
          exit(0);
        }
        std::string configfilename(pl+".json");
        NuConfig config;
        config.Read(configfilename);
      
        if (argc > 2){
          prescale = std::stoi(argv[2]);
        }
        else{
          prescale = config.GetDouble("prescale");
        }
        std::string dir = "";
        if (argc > 3) dir = std::string(argv[3]);
      ```
      </details>

      ---

</details>

<details>
<summary>MacroUtil (make anatuple chains)</summary>

2. Retrieve from **main configuration file**:

   1. PDG ID corresponding to the neutrino mode.
   2. path to MC playlist. 
   3. path to Data playlist.
   4. playlist name.
   5. tree name for reconstructed events, common to both MC and Data playlists.
   
      ---
      <details><summary>Relevant sidebands code</summary>

      In `CCQENu/make_hists/sidebands.C` (link [[block 1|https://github.com/MinervaExpt/CCQENu/blob/main/make_hists/sidebands.C#L265]], [[block 2|https://github.com/MinervaExpt/CCQENu/blob/main/make_hists/sidebands.C#L277-L282]]):
      ```C++
        int pdg = config.GetInt("pdg");
      ```
      ```C++
        const std::string mc_file_list(config.GetString("mcIn"));
        const std::string data_file_list(config.GetString("dataIn"));
        
        
        const std::string plist_string(config.GetString("playlist"));
        const std::string reco_tree_name(config.GetString("recoName"));
      ```
      </details>

      ---

3. Set boolean values:

   1. to include (or not) the MC Truth tree, which contains true information about reconstructed MC events.
   2. to indicate if something is a grid, which does not currently seem to do anything of consequence, but is a necessary argument below.

      ---
      <details><summary>Relevant sidebands code</summary>

      In `CCQENu/make_hists/sidebands.C`  ([[link|https://github.com/MinervaExpt/CCQENu/blob/main/make_hists/sidebands.C#L289-L290]]):
      ```C++
      const bool do_truth = true;
      const bool is_grid = false;
      ```
      </details>

      ---

4. Use above variables as arguments to generate a member of the `PlotUtils::MacroUtil` class, which:
   1. collects lists of files in playlists.
   2. contains infrastructure for looping through events in the Data, MC reco, and MC Truth trees.
   3. retrieves cumulative POT (protons on target) count from Data and MC playlists.

      ---
      <details><summary>Relevant sidebands code</summary>

      In `CCQENu/make_hists/sidebands.C` ([[link|https://github.com/MinervaExpt/CCQENu/blob/main/make_hists/sidebands.C#L292-L293]]):
      ```C++
        PlotUtils::MacroUtil util(reco_tree_name, mc_file_list, data_file_list,
                            plist_string, do_truth, is_grid);
      ```
      </details>
      <details><summary>Relevant MacroUtils code</summary>

      In `MAT/PlotUtils/MacroUtils.cxx` (link [[block 1|https://github.com/MinervaExpt/MAT/blob/main/PlotUtils/MacroUtil.cxx#L56-L65]], [[block 2|https://github.com/MinervaExpt/MAT/blob/main/PlotUtils/MacroUtil.cxx#L18-L31]], [[block 3|https://github.com/MinervaExpt/MAT/blob/main/PlotUtils/MacroUtil.cxx#L68-L73]]):
      ```C++
      //Data, MC reco, and Truth trees
      MacroUtil::MacroUtil(const std::string& reco_tree_name, const std::string& mc_file_list,
                           const std::string& data_file_list, const std::string& plist_name,
                           const bool wantsTruth, const bool is_grid): m_data(makeChainWrapperPtr(data_file_list, reco_tree_name)),
                                                                       m_mc(makeChainWrapperPtr(mc_file_list, reco_tree_name)),
                                                                       m_truth(wantsTruth?makeChainWrapperPtr(mc_file_list, "Truth"):(new ChainWrapper("Truth"))),
                                                                       m_data_pot(CountPOT(data_file_list)),
                                                                       m_mc_pot(CountPOT(mc_file_list))
      {
        CommonInitialization(plist_name, is_grid);
      }
      ```
      ```C++
      // Accumulate all POT in a "playlist" file
      double CountPOT(const std::string& fileName)
      {
        PlotUtils::ChainWrapper meta("Meta");
        meta.Add(fileName);
      
        const int nEntries = meta.GetEntries();
        assert((nEntries >= meta.GetChain()->GetListOfFiles()->GetEntriesFast())
               && "Each AnaTuple file should have exactly at least 1 entry for POT!");
      
        double pot_used = 0;
        for(int entry = 0; entry < nEntries; ++entry) pot_used += meta.GetValue("POT_Used", entry);
      
        return pot_used;
      }
      ```
      ```C++
      // Delegating constructor to reduce code duplication
      void MacroUtil::CommonInitialization(const std::string& plist_name, const bool is_grid)
      {
        m_plist_string = plist_name;
        m_is_grid = is_grid;
        TH1::AddDirectory(false);
      }
      ```
      In `MAT/PlotUtils/MacroUtils.h` (link [[block 1|https://github.com/MinervaExpt/MAT/blob/main/PlotUtils/MacroUtil.h#L23-L39]], [[block 2|https://github.com/MinervaExpt/MAT/blob/main/PlotUtils/MacroUtil.h#L52-L53]]):
      ```C++
            //Data, MC reco, and Truth trees
            MacroUtil(const std::string& reco_tree_name, const std::string& mc_file_list,
                      const std::string& data_file_list, const std::string& plist_name,
                      const bool wantsTruth, const bool is_grid);
        
            // All of these ChainWrapper pointers will be non-NULL.  Some of them
            // just might be empty.
            PlotUtils::ChainWrapper* m_data;
            PlotUtils::ChainWrapper* m_mc;
            PlotUtils::ChainWrapper* m_truth;
          
            // Program conditions
            std::string m_plist_string;
            bool m_is_grid;
          
            // POT counting
            double m_data_pot;
            double m_mc_pot;
      ```
      ```C++
            // Delegating some constructor work to reduce code duplication
            void CommonInitialization(const std::string& plist_name, const bool is_grid);
      ```
      </details>
      <details><summary>Relevant ChainWrapper code (basically all of it)</summary>

      In `MAT/PlotUtils/ChainWrapper.cxx` ([[link|https://github.com/MinervaExpt/MAT/blob/main/PlotUtils/ChainWrapper.cxx#L31-L124]]):
      ```C++
      PlotUtils::ChainWrapper::ChainWrapper(const char* name)
        : TreeWrapper(new TChain(name))
      {
        wrappingChain=true;
      }
      
      //===========================================================================
      
      int PlotUtils::ChainWrapper::AddFiles(const char* name)
      {
        // Urgh, downcast
        //TChain* ch=(TChain*)tree;
        TChain* ch= dynamic_cast<TChain*>(tree);
      
        //If name seems to be an xrootd URL
        if(std::string(name).find("root:") != std::string::npos)
        {
          const std::vector<std::string> fileNames = PlotUtils::glob(name, *gSystem);
          if(fileNames.empty())
          {
            FATAL(name);
          }
      
          for(std::vector<std::string>::const_iterator file = fileNames.begin();
              file != fileNames.end(); ++file)
          {
            ch->Add(file->c_str());
            fListOfFiles.push_back(*file);
          }
      
          return fileNames.size();
        }
      
        //else if not xrootd URL:
        glob_t g;
        glob(name, 0, 0, &g);
        //TODO: Check errno()?
      
        if ((int)g.gl_pathc == 0){
          std::cout << " ChainWrapper is unhappy with "<< name << std::endl;
         // FATAL(name)
        }
      
        for(int i=0; i<(int)g.gl_pathc; ++i){
          const char* filename=g.gl_pathv[i];
          ch->Add(filename);
          fListOfFiles.push_back(filename);
        }
        int ret=g.gl_pathc;
      
        globfree(&g);
      
        return ret;
      }
      
      //===========================================================================
      
      int PlotUtils::ChainWrapper::AddPlaylist(const char* name)
      {
        // Urgh, downcast
        //TChain* ch=(TChain*)tree;
        TChain* ch= dynamic_cast<TChain*>(tree);
      
        std::ifstream input_stream(name);
      
        if (!input_stream.is_open())
        {
          FATAL(name);
        }
        
        int nfiles = 0;
      
        while (!input_stream.eof()) {
      
            std::string item;
            input_stream >> item;
      
            if (input_stream.eof()) break;
      
            std::cout << "\tadding file: " << item << std::endl;
            fListOfFiles.push_back(item);
            nfiles += ch->Add(item.c_str());
        }
      
        return nfiles;
      }
      
      //===========================================================================
      
      int PlotUtils::ChainWrapper::Add(std::string name){
        if (name.find(".root") != std::string::npos) 
          return PlotUtils::ChainWrapper::AddFiles(name.c_str());
        else return PlotUtils::ChainWrapper::AddPlaylist(name.c_str());
      }
      ```
      </details>      

      ---

</details>

<details>
<summary>Setup systematics-related constants</summary>

5. 

</details>