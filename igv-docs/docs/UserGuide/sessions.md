<!---
The page title should not go in the menu
-->
<p class="page-title"> Sessions </p>

You can save the current state of an IGV session to a named session file. You can use that file to restore the IGV
session yourself or share it with colleagues, as long as they also have access to any data files that
were loaded when the session file was saved. For example, if the data files are loaded into IGV from a shared directory
and the IGV session file is saved to that shared directory, anyone with access to the directory can restore the saved
IGV session.

# Saving and using sessions

To save a session:

* Click _**Sessions > Save Session**_.
* Use the _Save Session_ window that pops up to select a target directory and file name for the new session file.

To restore a saved session:

* Click _**Sessions > Load Session from File**_.
* Use the _Open Session_ window that pops up to select a session file. IGV ends the current session and restores the saved session.

To reload a previously loaded session:

* Select it from the list of recent sessions in the _**Sessions**_ menu.

To clear the current session: 

* Click _**Sessions > New Session**_. This removes all data tracks and resets the view, but does not change the reference genome.


# Session autosave

IGV can automatically save recovery copies of your current session, so that you can recover it after a crash or pick up where you left off.

!!! note " "
    Autosave **does not update the session file you have open**. It only writes separate recovery copies to the `igv/autosave` directory. To update your own session file, use *Sessions > Save Session*.

There are two kinds of autosave, which work independently of each other:

|                    | Autosave on exit                         | Timed autosave                                 |
|--------------------|------------------------------------------|------------------------------------------------|
| **Default**        | On                                       | Off                                            |
| **When it saves**  | When you exit IGV                        | Every few minutes while IGV is running         |
| **Files kept**     | One, overwritten each time you exit      | The most recent ones, up to a number you set   |

To open a recovery copy, select it from the *Sessions > Recovered Sessions* menu. If you then use *Sessions > Save Session*, IGV asks for a file name and does not overwrite the recovery copy by default.

IGV manages the files in the `igv/autosave` directory and may delete them. Save your own session files in a different directory.

The autosave settings described below are in the *Session Recovery* section of the *General* tab in *File > Preferences*.

In IGV 3.0.0 and earlier, the menu is named *Autosaved Sessions*, the preferences section is named *Session Autosave*, and the settings are worded differently but work the same way.

## Autosave on exit
When you exit IGV, a copy of your current session is saved to the `igv/autosave` directory with the name `exit_session_autosave.json`. Each time you exit IGV, that file is overwritten.

**Autosave on exit is enabled by default.** To turn it off, uncheck *Save a recovery copy of the session on exit*.

## Timed autosave
Timed autosave saves a new copy of your current session at regular intervals while IGV is running. If IGV closes unexpectedly, you can go back to one of these copies. The files are named with the local date and time of the save, for example `session_autosave_2026-12-03T15_54_08.681.json`.

**Timed autosave is disabled by default.** Two settings control it:

* *Number of timed recovery copies to keep*: set this to 1 or more to turn on timed autosave. When there are more files than this, IGV deletes the oldest. The default, 0, turns timed autosave off.
* *Minutes between recovery copies*: the default is 10.

Restart IGV after turning on timed autosave or changing how often it saves.

## Autoload
To have IGV open your last recovery copy when it starts, check *Reopen the most recent recovery copy on startup*. This is off by default. IGV loads the most recent file in the `igv/autosave` directory. That is usually the session from when you last exited, or the last timed autosave if IGV closed unexpectedly and timed autosave was on.

This setting is ignored if you start IGV from the command line with a session file, data files, or a batch script.


# Session file format

!!! note " "  
    The following description is for IGV version 2.1 and greater


 Session files describe the session in XML. If you wish to manually create or edit a session file, use the
information below to better understand the components of each session file.

### Session XML hierarchy

```
<Session>
     <Resources>
          <Resource>
     <Panel>
          <Track>
              <DataRange>
```

### Session components
#### Required
These elements are required in a session file. All session files must follow XML standards.

* _**<Session\>**_ Contains information about the general state of IGV when the session was saved
    * _genome_ = The genome id.
        * A file path or URL to an indexed fasta or .genome file can be used in place
          of the genome id. The path can be absolute or relative to the parent directory of the session file.
    * _locus_ = The genomic range selected when the session was saved
    * _version_ = The session version (this must equal '3')
* _**<Resources\>**_ An enclosing element for all Resource elements
* _**<Resource\>**_ Contains the location and other important information for your data files
    * _name_ = The name of the track for single track files
    * _path_ = The file path or URL to the track file
    * _index_ = An optional path or URL to an index file
    * _url_ = An optional URL to associate with features of the track

#### Optional 
These elements are optional in a session file and are added by IGV to help determine the placement of the
data and visual style choices.

* _**<Panel\>**_ Contains information about the placement of Tracks in the visual panels
    * _name_ = The display name for the Panel
    * _height_ = The default height for the Panel
    * _width_ = The default width for the Panel
* **<Track\>** Details information about every track in a session
    * _color_ = The default color for the data in the track
    * _expand_ = Whether the track is expanded or not
    * _height_ = The default height of the track
    * _id_ = The id assigned by IGV to this track
    * _name_ = The display name for the track
    * _renderer_  = The renderer to be used with this Track (non-default)
    * _visible_ = Whether the track is visible or loaded in the background
    * _windowFunction_ = The function to be used when displaying data
* _**<DataRange\>**_ A set of attributes used to determine the look of the Panel
    * _baseline_ =
    * _drawbaseline_ =
    * _flipAxis_ =
    * _maximum_ =
    * _minimum_ =
    * _type_ =

### Example session file

The XML below is an example of a simple session created by IGV.

```
<?xml version="1.0" encoding="UTF-8"?>
<Global genome="hg18" locus="All" version="3">
  <Resources>
    <Resource url="http://genome.cse.ucsc.edu/cgi-bin/hgTrackUi?g=rnaGene" label="RNA Genes" name="RNA Genes" path="http://www.broadinstitute.org/igvdata/annotations/hg18/rna\_genes.bed"/>
    <Resource url="http://genome.cse.ucsc.edu/cgi-bin/hgTrackUi?g=wgRna" label="sno/miRNA" name="sno/miRNA" path="http://www.broadinstitute.org/igvdata/annotations/hg18/sno\_mirna.bed"/>
  </Resources>
  <Panel height="445" name="DataPanel" width="1000">
    <Track color="0,0,178" colorScale="ContinuousColorScale;0.0;20.0;255,255,255;0,0,178" displayName="Non coding RNA" expand="false" height="45" id="http://www.broadinstitute.org/igvdata/annotations/hg18/rna\_genes.bed" name="RNA Genes" renderer="BASIC\_FEATURE" visible="true" windowFunction="count">
      <DataRange baseline="0.0" drawBaseline="true" flipAxis="false" maximum="20.0" minimum="0.0" type="LINEAR"/>
    </Track>
    <Track color="0,0,178" colorScale="ContinuousColorScale;0.0;20.0;255,255,255;0,0,178" displayName="sno miRNA" expand="false" height="45" id="http://www.broadinstitute.org/igvdata/annotations/hg18/sno\_mirna.bed" name="sno/miRNA" renderer="BASIC\_FEATURE" visible="true" windowFunction="count">
      <DataRange baseline="0.0" drawBaseline="true" flipAxis="false" maximum="20.0" minimum="0.0" type="LINEAR"/>
    </Track>
  </Panel>
  <Panel height="65" name="FeaturePanel" width="1000">
    <Track color="0,0,178" colorScale="ContinuousColorScale;0.0;20.0;255,255,255;0,0,178" displayName="RefSeq genes" expand="false" height="30" id="Genes" name="Genes" renderer="BASIC\_FEATURE" visible="true" windowFunction="count">
      <DataRange baseline="0.0" drawBaseline="true" flipAxis="false" maximum="20.0" minimum="0.0" type="LINEAR"/>
    </Track>
  </Panel>
</Global>
```