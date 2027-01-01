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

* Click _**File > Save Session**_.
* Use the _Save Session_ window that pops up to select a target directory and file name for the new session file.

To restore a saved session:

* Click _**File > Open Session**_.
* Use the _Open Session_ window that pops up to select a session file. IGV ends the current session and restores the saved session.

To reload a previously loaded session:

* Click _**File  > Reload Session**_.

To clear the current session: 

* Click _**File > New Session**_. This removes all data tracks and resets the view, but does not change the reference genome.


# Session autosave

IGV supports the ability to autosave your current session in the `igv/autosave` directory.  These session files can then be loaded through the *File > Autosaved Sessions* menu.  

Two autosave methods are supported:

* Autosave on exit
* Timed autosave

## Autosave on exit
Whenever you exit IGV, a copy of your current session will be saved to the `igv/autosave` directory with the name `exit_session_autosave.xml`.  Each time you exit IGV, that file will be overwritten with a new save of the current session.

**Autosave on exit is enabled by default**.  Autosave on exit can be enabled/disabled via  the *General* tab in *View > Preferences*.

## Timed autosave
You have the option of enabling a periodic autosave of your current session in IGV.  This works by saving a copy of your current session every x minutes to the `igv/autosave` directory, named in the form `session_autosave[timestamp].xml` where `[timestamp]` is the current date and time at the time of the autosave, in [ISO 8601 UTC date and time format](https://en.wikipedia.org/wiki/ISO_8601).   

**Timed autosave is disabled by default.** There are two options in the *General* tab of the *View > Preferences* window menu for timed autosave.  You can set how often the autosave should be done by setting the value for *How often, in minutes, to autosave the current session*.  You can set how many autosave files created by the timed autosave to keep by setting the value for *How many timed autosave session files to keep*.  Setting this option to 0 (which is the default) disables timed autosave.

## Autoload
IGV provides the option to automatically load your last autosave on startup.  This can be enabled in the *General* tab of the *View > Preferences* window.  If this is enabled, when you open IGV, the most recent session file in the `igv/autosave` directory will be loaded, if there is one.  This setting will be ignored if running IGV from the command line and specifying a file to open on start.


# Session file format

IGV 3.0 and later save sessions in JSON format. This is the same format used by the IGV-Web app. You don't need to know the
format to save and load sessions, but this section will help if you want to create or edit a session file by hand.

!!! note " "
    An easy way to start is to set up the tracks you want in IGV, save the session, and edit the saved file. Session files must be valid JSON, and the file name must end in `.json`.

IGV can still load the XML session files saved by earlier versions, but no longer saves them. To convert an XML session to JSON, load it and then save it.

### Example session file

This session loads the hg38 genome, a signal track with a fixed data range, and a file of regions.

```json
{
  "genome": "hg38",
  "locus": "chr8:127,720,000-127,760,000",
  "tracks": [
    {
      "name": "GM12878 H3K27ac",
      "url": "https://www.encodeproject.org/files/ENCFF087YCU/@@download/ENCFF087YCU.bigWig",
      "color": "200,0,0",
      "height": 80,
      "min": 0,
      "max": 50
    },
    {
      "name": "My regions",
      "url": "data/regions.bed",
      "displayMode": "EXPANDED"
    }
  ]
}
```

### Session properties

Either `genome` or `reference` is required. Everything else is optional.

| Property     | Description |
|--------------|-------------|
| `genome`     | The ID of a genome, such as `"hg38"`, or the path or URL of a genome file. The genome's default annotation tracks are loaded automatically. |
| `reference`  | A full definition of the reference genome, used in place of `genome`. See [Reference genome](#reference-genome) below. |
| `locus`      | The genomic region to display, or `"All"` for the whole genome. |
| `tracks`     | The list of tracks. See [Track properties](#track-properties) below. |
| `roi`        | Regions of interest. See [Regions of interest](#regions-of-interest) below. |
| `sampleinfo` | A list of sample information files, each with a `url`. |

Files saved by IGV contain additional properties that record other display settings.

### File locations

The location of a file can be a URL or a local file path. Relative paths are relative to the directory that contains the session
file, so you can move or share a session together with its data files. In the example above, `data/regions.bed` is in
a `data` directory next to the session file.

By default IGV saves local files with their full path. To save relative paths instead, check *Use relative paths when writing
sessions* in the *General* tab in *File > Preferences*.

Sessions that will be opened in the IGV-Web app must use URLs for all files.

### Track properties

| Property           | Description |
|--------------------|-------------|
| `url`              | The URL or file path of the track's data file. IGV saves local file paths as `path` instead. Both are accepted. |
| `indexURL`         | The URL or file path of the index file. Only needed if the index is not in the same place as the data file with the standard name. |
| `format`           | The file format, such as `"bed"` or `"bigwig"`. Only needed if IGV can't tell from the file name. |
| `type`             | The track type, such as `"wig"`, `"annotation"`, or `"variant"`. Usually determined from the file. See also [Alignment files](#alignment-files) below. |
| `name`             | The track name. |
| `order`            | A number giving the track's position. Tracks with lower numbers are displayed first. If you leave it out of all tracks, they are displayed in the order listed. |
| `color`            | The track color, as red, green, and blue values from 0 to 255: `"200,0,0"`. |
| `altColor`         | The alternate color, in the same form. For numeric data, used for negative values. |
| `height`           | The track height in pixels. |
| `displayMode`      | `"COLLAPSED"`, `"EXPANDED"`, or `"SQUISHED"`. |
| `visibilityWindow` | The largest region, in base pairs, for which features are displayed. |

These properties apply to tracks of numeric data:

| Property         | Description |
|------------------|-------------|
| `autoscale`      | `true` to scale the track to the data in view. This takes priority over `min` and `max`. |
| `min`, `max`     | A fixed data range, used unless `autoscale` is `true`. |
| `logScale`       | `true` for a log scale. |
| `graphType`      | `"BAR_CHART"`, `"SCATTER_PLOT"`, `"LINE_PLOT"`, or `"HEATMAP"`. |
| `windowFunction` | How values are summarized when zoomed out: `"mean"`, `"max"`, or `"min"`. |

### Alignment files

An alignment file such as a BAM or CRAM file can be displayed as up to three tracks: coverage, splice junctions, and alignments. To
include more than one of these, add an entry for each to `tracks`, with the same `url` and a different `type`.

```json
{
  "genome": "hg19",
  "locus": "chr12:98,985,464-99,002,145",
  "tracks": [
    {
      "type": "coverage",
      "name": "Heart coverage",
      "url": "https://raw.githubusercontent.com/igvteam/igv-data/refs/heads/main/data/tutorials/rna/heart_slc25a3.bam"
    },
    {
      "type": "junction",
      "name": "Heart junctions",
      "url": "https://raw.githubusercontent.com/igvteam/igv-data/refs/heads/main/data/tutorials/rna/heart_slc25a3.bam"
    },
    {
      "type": "alignment",
      "name": "Heart",
      "url": "https://raw.githubusercontent.com/igvteam/igv-data/refs/heads/main/data/tutorials/rna/heart_slc25a3.bam"
    }
  ]
}
```

### Overlaid tracks

To overlay numeric tracks, use an entry with the type `"merged"` that contains its own list of `tracks`.

```json
{
  "genome": "hg38",
  "locus": "chr8:127,720,000-127,760,000",
  "tracks": [
    {
      "type": "merged",
      "name": "H3K27ac and H3K4me3",
      "height": 80,
      "tracks": [
        {
          "name": "H3K27ac",
          "url": "https://www.encodeproject.org/files/ENCFF087YCU/@@download/ENCFF087YCU.bigWig",
          "color": "200,0,0"
        },
        {
          "name": "H3K4me3",
          "url": "https://www.encodeproject.org/files/ENCFF452JBK/@@download/ENCFF452JBK.bigWig",
          "color": "0,0,178"
        }
      ]
    }
  ]
}
```

### Regions of interest

Regions of interest are listed in `features`. Start positions are zero-based, as in a BED file. The `description` is optional.

```json
"roi": [
  {
    "features": [
      {"chr": "chr8", "start": 127735000, "end": 127742000, "description": "MYC"}
    ]
  }
]
```

### Reference genome

When IGV saves a session it usually writes a `reference` property with the full genome definition, rather than a `genome` ID. You
can also use `reference` to define your own genome, for example from a FASTA file and its index:

```json
{
  "reference": {
    "id": "my_genome",
    "name": "My genome",
    "fastaURL": "genome/my_genome.fa",
    "indexURL": "genome/my_genome.fa.fai",
    "tracks": [
      {
        "name": "Genes",
        "url": "genome/genes.gff3"
      }
    ]
  },
  "tracks": []
}
```

The other properties are described in [IGV reference genome JSON](../../FileFormats/Genomes/#igv-reference-genome-json). The `tracks` in `reference` are the genome's annotation tracks. Don't list them again in the session's own `tracks`.
