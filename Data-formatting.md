
A readname at the end of the pipeline should look similar to this:
```
>Fl.Id:1;Rd.Id:10;Rd.Ln:2373;Cr.Id:1;Cr.SBp:30;Cr.EBp:2370;Cr.SPr:1;Cr.EPr:2;Fr.Id:2;Fr.SBp:50;Fr.EBp:637;Fr.SRs:1;Fr.ERs:2
```
All of the information in the read name at this point indicates how the particular fragment came to be. This is necessary for further processing and interpretation of the results.  
Additionally, the mapped data may then be put into a Pandas dataframe. This dataframe uses a more descriptive column names and adds the mapping information in additional columns.  

The meaning of each field in both the read name and the Pandas dataframe is shown in this table:

 Tag  |    Dataframe     |    Step     | Meaning
 ---- | ---------------- | ----------- | ---------
Fl.Id | FileId           | splitfq     | File number the read originates from. We assumed one may provide the pipeline with multiple fastq files at once. First file is 1, second file is 2, etc.
Rd.Id | ReadId           | splitfq     | The read number, ever increasing independent of Fi.Id. 
Rd.Ln | ReadLen          | splitfq     | The read length, the amount of basepairs.
Cr.Id | CircleId         | cleavereads | The circle index, numbered within the read.
Cr.SBp| CircleStartBp    | cleavereads | The circle start position in respect to the read fragment at this point.
Cr.EBp| CircleEndBp      | cleavereads | The circle end position   in respect to the read fragment at this point.
Cr.SPr| CircleStartPr    | cleavereads | The Id of the index primer that marked the start of this circle. This equals 0 if no primer was found from the beginning of the read.
Cr.EPr| CircleEndPr      | cleavereads | The Id of the index primer that marked the end of this circle. This equals 0 if no primer was found until the end of the read.
Fr.Id | FragmentId       | splitreads  | The fragment index, numbered within the circle. Unless cleavereads was not applied, then in respect to Rd.
Fr.SBp| FragmentStartBp  | splitreads  | The fragment start position in respect to the read fragment at this point. In respect to their previously determined circle, if fragments were cut by the primers detected in them.
Fr.EBp| FragmentEndBp    | splitreads  | The fragment end position in respect to the read fragment at this point. In respect to their previously determined circle, if fragments were cut by the primers detected in them
Fr.SRs| FragmentStartRes | splitreads  | The Id of the restriction site basepair sequence that marked the start of this fragment.
Fr.ERs| FragmentEndRes   | splitreads  | The Id of the restriction site basepair sequence that marked the end of this fragment.
n/a   | AlnChr           | export      | The chromosome this fragment was aligned to.
n/a   | AlnStart         | export      | The starting bp position this fragment was aligned to.
n/a   | AlnEnd           | export      | The ending bp position this fragment was aligned to.
n/a   | AlnStrand        | export      | The strand this fragment was aligned to (forward, reverse).
n/a   | AlnSkipLeft      | export      | The amount of bp from start of the fragment that were skipped in the alignment. 
n/a   | AlnSkipRight     | export      | The amount of bp from end of the fragment that were skipped in the alignment. 
n/a   | ExtStartId       | export      | The index of the upstream restriction site this fragment was most likely cut at. Indexes are those used in the refrestr.npz file.
n/a   | ExtEndId         | export      | The index of the downstream restriction site this fragment was most likely cut at. Indexes are those used in the refrestr.npz file.
n/a   | ExtStart         | export      | The bp position where the upstream restriction site starts.
n/a   | ExtEnd           | export      | The bp position where the downstream restriction site ends.
n/a   | ExtLig           | export      | Whether or not the fragment was a 'new' sequence. Subsequent neighboring fragments (after mapping) were likely not cut in the first place, while the pipeline just cuts at any bp combination looking like a restriction site.
n/a   | Duplicate        | markdup     | Whether or not the circle this fragment is part of was likely a duplicate of another circle.
n/a   | FlatId           | flatten     | An index for the amount of unique stretches in the circle, 