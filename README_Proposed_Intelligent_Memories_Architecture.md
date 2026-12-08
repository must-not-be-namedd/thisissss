# PictoPy Memories --- Proposed Intelligent Event-Grouping Architecture

## 1. Purpose

This document defines a proposed evolution of PictoPy Memories focused
on substantially improving event-grouping accuracy.

The system should better determine:

-   **What happened:** infer the likely activity, scene or event
    represented by a set of photos.
-   **When it happened:** establish a reliable event time range using
    capture timestamps and their confidence.
-   **Which photos belong together:** group related media while
    separating unrelated activities, even when they occur close together
    in time or location.
-   **Which media best represents the event:** select a coherent,
    diverse and chronologically meaningful set of photos and videos.
-   **Why the group was created:** retain evidence and confidence
    information to explain the grouping and support correction.

The proposal preserves the existing frontend, story viewer, FastAPI API
and SQLite persistence model wherever practical. The primary change is
to backend event discovery, clustering and refinement. This is a target
design, not a claim that the changes are already implemented.

## 2. Design principles

1.  Use multiple independent signals. Time, GPS, visual embeddings,
    semantic labels, people, scene and activity cues should contribute
    together.
2.  Treat time and location as evidence, not absolute truth. A gap or
    distance can suggest a split, but context should be considered.
3.  Represent uncertainty. Capture-date source, timezone confidence,
    location accuracy and model confidence should be retained.
4.  Separate event discovery from photo selection. First determine which
    media form an event; then select representative media for its story.
5.  Support split and merge decisions. Refine first-pass clusters to
    separate distinct activities and join related segments where
    evidence supports it.
6.  Preserve deterministic safeguards. Duplicate removal, media limits,
    chronological ordering, user state and persistence should remain
    controlled and testable.
7.  Degrade gracefully. If embeddings, GPS or a model are unavailable,
    continue with available signals and lower confidence rather than
    failing.
8.  Make user corrections meaningful. Record actions such as removing a
    photo, merging memories or splitting a memory as feedback.

## 3. Proposed architecture and flow

``` text
Photo and video library
          |
          v
Media indexing and metadata extraction
          |
          v
Capture-time normalization and provenance
          |
          +-----------------------------+
          |                             |
          v                             v
GPS / location features        Existing semantic labels,
                               image embeddings and people signals
          |                             |
          +--------------+--------------+
                         |
                         v
              Per-media feature records
                         |
                         v
              Candidate event generation
          (temporal windows + spatial context
           + visual/semantic similarity retrieval)
                         |
                         v
             Multi-signal event clustering
          (time + location + visual + semantic
           + people + scene/activity evidence)
                         |
                         v
             Cluster refinement and validation
          (split, merge, outlier review, confidence)
                         |
                         v
                Event understanding
          (event category, time range, location,
           supporting evidence and confidence)
                         |
                         v
             Representative media selection
          (quality, diversity, duplicates, coverage)
                         |
                         v
             Memory title and story metadata
          (template or optional AI-generated text)
                         |
                         v
              Existing SQLite persistence
                         |
                         v
             Existing FastAPI memory endpoints
                         |
                         v
          Existing React Query and Memories UI
                         |
                         v
                Memory Story Viewer
                         |
                         v
             User feedback and corrections
                         |
                         +----> curation feedback
```

## 4. Proposed component responsibilities

  -----------------------------------------------------------------------
  Component               Proposed responsibility Problem addressed
  ----------------------- ----------------------- -----------------------
  Media indexer           Continue discovering    Preserves existing
                          images/videos and       ingestion.
                          storing media records.  

  Capture-time normalizer Parse capture time,     Reduces incorrect dates
                          retain source and       and timezone-related
                          timezone/offset when    splits.
                          known, normalize        
                          comparable instants and 
                          record uncertainty.     

  Location feature        Retain GPS coordinates  Improves location
  extractor               and accuracy; derive    grouping with
                          spatial context without incomplete GPS data.
                          treating missing GPS as 
                          a boundary.             

  Visual feature provider Reuse existing          Finds visually related
                          embeddings and compute  photos when timestamps
                          them for eligible media are imperfect.
                          when missing.           

  Semantic feature        Reuse labels and        Adds evidence about
  provider                scores; optionally      what photos depict.
                          enrich scene and        
                          activity concepts.      

  People/context feature  Reuse face/person       Helps connect photos
  provider                signals and             from the same gathering
                          known-person            or distinguish groups.
                          information where       
                          available.              

  Candidate event         Retrieve likely related Avoids relying only on
  generator               media using broad       fixed chronological
                          temporal windows and    segmentation.
                          similarity-based        
                          neighbours.             

  Multi-signal event      Combine temporal,       Improves event
  clusterer               spatial, visual,        coherence and reduces
                          semantic and            accidental
                          people/context          merges/splits.
                          evidence.               

  Cluster refiner         Detect mixed clusters,  Corrects first-pass
                          split distinct          grouping errors.
                          activities, merge       
                          compatible adjacent     
                          clusters and identify   
                          outliers.               

  Event interpreter       Assign event category,  Determines what
                          approximate time range  happened and when, with
                          and optional            traceable uncertainty.
                          location/context with   
                          confidence and          
                          evidence.               

  Memory selector         Choose representative,  Prevents repetitive or
                          high-quality and        poor-quality stories.
                          diverse photos/videos   
                          from a validated event. 

  Story metadata          Create a concise title  Improves readability
  generator               and optional            without inventing
                          description from        unsupported details.
                          validated event facts.  

  Persistence/API/UI      Extend existing memory  Minimizes disruption to
                          records and endpoints   working layers.
                          as needed; retain       
                          current card and story  
                          experience.             

  Feedback processor      Record user corrections Aligns future grouping
                          such as add/remove,     with user expectations.
                          split or merge          
                          decisions.              
  -----------------------------------------------------------------------

## 5. Multi-signal event grouping

### 5.1 Build a feature record for each media item

For every image or video, construct a feature record containing only
signals that are actually available.

  -----------------------------------------------------------------------
  Feature                 Example information     Use in grouping
  ----------------------- ----------------------- -----------------------
  Capture time            Timestamp, source,      Establishes
                          timezone/offset,        chronological proximity
                          confidence              and event boundaries.

  Location                Coordinates, accuracy   Identifies nearby media
                          and derived distance    and possible travel
                                                  transitions.

  Visual embedding        Numeric representation  Finds visually similar
                          of image content        images and repeated
                                                  scenes.

  Semantic labels         Objects, scenes,        Helps infer what a
                          activities or concepts  photo depicts.
                          with scores             

  People signals          Face/person presence or Helps identify
                          known-person            recurring participants
                          identifiers where       or gatherings.
                          supported               

  Media quality           Blur, exposure,         Primarily supports
                          resolution and related  representative
                          signals                 selection, not event
                                                  identity.

  Media type              Image/video, duration   Supports mixed-media
                          and capture time        event stories.
  -----------------------------------------------------------------------

Missing features must be represented as unavailable, not as negative
evidence. Missing GPS, for example, must not imply that two photographs
were taken far apart.

### 5.2 Generate candidate relationships

Instead of immediately splitting the complete chronological list at a
fixed time threshold:

1.  Retrieve nearby media within a configurable temporal search window.
2.  Retrieve visually similar media using embedding similarity.
3.  Retrieve media sharing meaningful semantic concepts.
4.  Use location proximity when reliable coordinates exist.
5.  Use people/context signals when available.
6.  Build candidate relationships between media items or small groups.

The retrieval window should be broad enough to find related photos but
should not define the final event. A trip can last multiple days, while
unrelated events can occur within the same hour.

### 5.3 Calculate a multi-signal relationship score

A conceptual model is:

``` text
relationship_score =
    w_time      * temporal_similarity
  + w_location  * spatial_similarity
  + w_visual    * visual_similarity
  + w_semantic  * semantic_similarity
  + w_people    * people_context_similarity
```

Weights must be configurable and validated against a labelled test set.
They are not final constants.

-   Normalize each available signal to a comparable range.
-   Renormalize weights over available signals only.
-   Track which signals contributed to the score.
-   Do not treat missing GPS, embeddings or people information as zero
    similarity.
-   Apply hard constraints only when there is strong evidence, such as
    impossible chronology or clearly incompatible metadata.
-   Keep separate thresholds for candidate retrieval, cluster membership
    and final event confidence.

### 5.4 Cluster and refine

Use relationship scores to form initial event clusters, then refine
them:

-   **Split:** separate subgroups when visual, semantic, location or
    temporal evidence indicates distinct activities.
-   **Merge:** join adjacent clusters when they share strong
    visual/semantic/context evidence and their time/location
    relationship is plausible.
-   **Outliers:** identify media that do not fit. Do not automatically
    discard them when evidence is weak; retain them as uncertain or
    allow user correction.
-   **Event boundaries:** derive start and end from trusted member
    timestamps while retaining uncertainty where timestamps are missing
    or unreliable.
-   **Confidence:** calculate cluster confidence from cohesion, signal
    coverage, cluster size and conflicting evidence.

The result is an event cluster with a confidence score and an
explanation of the evidence used.

## 6. Event understanding: what happened and when

After clustering, create an event description record. Distinguish
observed evidence from inferred labels.

  -----------------------------------------------------------------------
  Event attribute                     Proposed derivation
  ----------------------------------- -----------------------------------
  Event start                         Earliest reliable capture timestamp
                                      among accepted members.

  Event end                           Latest reliable capture timestamp
                                      among accepted members.

  Event date                          Derived from normalized event time
                                      range and configured display
                                      timezone.

  Event location                      Common or representative location
                                      when GPS evidence is sufficiently
                                      reliable.

  Event category                      Inferred from semantic labels,
                                      visual context and available
                                      activity cues.

  Participants                        Derived only from supported people
                                      signals; do not invent identities.

  Confidence                          Based on cluster cohesion, signal
                                      availability and agreement between
                                      signals.

  Evidence                            Store signals and member
                                      relationships supporting the event
                                      assignment.
  -----------------------------------------------------------------------

The system should not claim "birthday party" solely because it detects a
cake. It should require supporting context such as decorations, people,
celebration-related labels or a coherent sequence. If evidence is
insufficient, use a broader category or neutral date/location title.

## 7. Timestamp and timezone improvements

Reliable event grouping depends on reliable time interpretation.

1.  Preserve the original timestamp and its source, such as EXIF,
    Takeout sidecar, QuickTime or filesystem metadata.
2.  Preserve an explicit timezone offset when the source provides one.
3.  Store a normalized UTC instant when the source provides enough
    information to identify one.
4.  Retain the original local wall-clock value for display and
    provenance.
5.  Record whether a timestamp is trusted, inferred or uncertain.
6.  Do not silently convert an untrusted filesystem modification time
    into a trusted capture time.
7.  When no reliable capture time exists, allow visual/semantic/location
    clustering to propose a group, but mark its event time as uncertain.
8.  Choose and document a consistent display-timezone policy for event
    dates and anniversaries.
9.  Handle daylight-saving transitions and mixed aware/naïve timestamps
    explicitly.
10. Add migration and compatibility tests before changing the existing
    database representation.

A possible media-time model is:

  -----------------------------------------------------------------------
  Field                               Purpose
  ----------------------------------- -----------------------------------
  `captured_at_utc`                   Normalized UTC instant when
                                      reliably derivable.

  `captured_at_local`                 Original or interpreted local
                                      wall-clock value.

  `captured_timezone`                 Timezone or offset when known.

  `capture_time_source`               EXIF, Takeout, QuickTime,
                                      filesystem or other source.

  `capture_time_confidence`           Trusted, inferred or uncertain
                                      classification, optionally with a
                                      numeric score.
  -----------------------------------------------------------------------

Finalize the schema only after reviewing existing image/video tables and
migration conventions.

## 8. Representative photo and video selection

Event grouping and story selection must be separate stages.

After a cluster is validated:

1.  Remove near-duplicates using visual similarity and capture-time
    evidence.
2.  Rank photos using quality, semantic relevance, people/context
    relevance and event representativeness.
3.  Preserve temporal coverage so the story shows the progression of the
    event.
4.  Preserve visual diversity so the story does not contain many nearly
    identical frames.
5.  Retain important moments even if they are not the highest-resolution
    images.
6.  Include eligible videos in the same chronological sequence.
7.  Select a cover image representative of the event, not merely the
    highest-scoring image under one narrow metric.
8.  Enforce configurable media-count and video-duration limits.
9.  Store the reason each selected item was included and its selection
    score.

The existing shared selection pipeline can be extended rather than
discarded.

## 9. Memory title and description generation

Generate titles and descriptions only after the event cluster has been
validated.

``` text
Validated event cluster
        |
        v
Extract supported facts
(date, duration, location, semantic category)
        |
        v
Check confidence and missing information
        |
        v
Generate concise title and optional description
        |
        v
Validate generated text against event evidence
        |
        v
Save title/description with provenance
```

Use neutral fallback titles when confidence is low. Generated text must
not invent a location, participant, relationship or event type
unsupported by the evidence. Keep generated narrative fields separate
from factual timestamps and metadata.

## 10. Proposed data model additions

Keep the existing `memories`, `memory_images`, `memory_videos` and
`memory_runs` tables as the foundation.

  -----------------------------------------------------------------------
  Entity or field                     Purpose
  ----------------------------------- -----------------------------------
  Event confidence                    Stores confidence in the overall
                                      grouping.

  Event evidence                      Stores which signals supported the
                                      cluster and relevant scores.

  Event category                      Stores inferred event type and
                                      confidence.

  Event location                      Stores representative location only
                                      when supported.

  Capture-time provenance             Stores source, timezone and trust
                                      information for media timestamps.

  Cluster version                     Identifies the algorithm/model
                                      version used to create a memory.

  Membership confidence               Records confidence that an
                                      individual media item belongs to a
                                      memory.

  User corrections                    Records user-driven add/remove,
                                      split or merge decisions.

  Generated text provenance           Distinguishes user-authored,
                                      template-generated and
                                      model-generated
                                      titles/descriptions.
  -----------------------------------------------------------------------

Do not add every field automatically. Review current schemas, query
patterns, migrations and data-retention requirements first. Keep large
embeddings in the existing media/embedding storage mechanism where
appropriate rather than duplicating them in memory rows.

## 11. Current architecture versus proposed architecture

  ---------------------------------------------------------------------------------
  Area              Current            Proposed improvement       Expected benefit
                    implementation                                
  ----------------- ------------------ -------------------------- -----------------
  Candidate         Anniversary,       Unified candidate          Finds related
  discovery         semantic and       retrieval using time,      photos outside
                    import triggers    location, visual and       rigid time
                                       semantic neighbours;       windows
                                       retain anniversary         
                                       discovery separately       

  Temporal grouping Fixed eight-hour   Time becomes a weighted    Fewer accidental
                    import split and   signal with confidence and splits and merges
                    36-hour semantic   context                    
                    occurrence split                              

  Location grouping Split only when    Use proximity, accuracy    Better grouping
                    both adjacent      and travel context as      with partial GPS
                    photos have GPS    weighted evidence          coverage
                    and distance                                  
                    exceeds 40 km                                 

  Visual            Existing           Use visual similarity in   Better
  understanding     embeddings support candidate retrieval,       recognition of
                    semantic cohesion  membership and refinement  visually related
                    and duplicate                                 event photos
                    filtering                                     

  Semantic          Top-two label and  Combine multiple semantic  Better
  understanding     upper-half ranking concepts and               understanding of
                    rules              scene/activity evidence    what is happening

  People context    Face/person        Use supported people       Better continuity
                    signals contribute co-occurrence as an        across gatherings
                    to image scoring   additional relationship    
                                       signal                     

  Missing           Photos without     Permit uncertain-time      Fewer meaningful
  timestamps        trusted capture    candidate discovery using  photos silently
                    dates are excluded other signals without      excluded
                    from date-based    pretending the date is     
                    candidate pools    known                      

  Timezone handling Mostly naïve local Preserve provenance and    More consistent
                    wall-clock         offsets; normalize         dates and
                    timestamps         reliable instants and      boundaries
                                       define display timezone    

  Cluster           Limited            Explicit split, merge,     More coherent
  refinement        trigger-specific   outlier and confidence     event clusters
                    merging and import stages                     
                    outlier trimming                              

  Event             Titles are largely Infer event category from  More informative
  interpretation    date-based or      validated evidence and use memory cards
                    derived from       safe title generation      
                    qualifying labels                             

  Media selection   Weighted ranking,  Retain safeguards and add  Better story
                    duplicate          quality, diversity and     quality
                    suppression and    event-representativeness   
                    time buckets       objectives                 

  Personalization   Configurable       Record explicit            Better alignment
                    signals and        corrections and use them   with user
                    viewed/dismissed   as feedback                expectations
                    state                                         

  Observability     Generation-run     Add cluster evidence,      Easier debugging
                    status and memory  confidence, algorithm      and
                    score              version and rejection      explainability
                                       reasons                    
  ---------------------------------------------------------------------------------

## 12. How the proposed architecture addresses the problem

The central problem is that time proximity and a small set of fixed
thresholds are imperfect proxies for event identity.

The proposed architecture improves grouping because:

-   Photos can be connected through visual and semantic similarity even
    when separated by a longer time gap.
-   Photos taken close together can be separated when their scenes,
    activities or context are clearly different.
-   Location is used with GPS accuracy and availability rather than as a
    simple binary split rule.
-   People and scene/activity signals provide context beyond timestamps.
-   Cluster refinement can split mixed groups and merge related
    subgroups.
-   Confidence and evidence allow uncertain cases to be handled
    conservatively.
-   Timestamp provenance prevents an imported or modified file date from
    being mistaken for a verified capture date.
-   Representative selection remains a distinct stage, so event
    detection is not distorted by the need to choose a small number of
    story slides.
-   User corrections provide a path for improving future grouping.

The expected result is a higher proportion of memories whose photos
genuinely belong to the same event, with fewer unrelated photos mixed
together and fewer coherent events fragmented into multiple memories.

## 13. Evaluation plan

Do not judge improvement only by whether the new system creates more
memories. Measure whether its groups are more accurate.

Build a manually reviewed evaluation dataset containing:

-   Events with reliable timestamps and GPS.
-   Events with missing GPS.
-   Events with missing or uncertain capture dates.
-   Multi-day trips.
-   Multiple unrelated activities on the same day.
-   Similar-looking events occurring on different dates.
-   Small events with fewer than five or six photos.
-   Events with both photos and videos.
-   Libraries containing duplicate bursts and near-duplicate images.

Use human-labelled reference groupings and compare the current and
proposed systems.

  -----------------------------------------------------------------------
  Metric                              What it measures
  ----------------------------------- -----------------------------------
  Pairwise precision                  Of photo pairs grouped together,
                                      how many truly belong together?

  Pairwise recall                     Of photo pairs that truly belong
                                      together, how many did the system
                                      group together?

  F1 score                            Balance between pairwise precision
                                      and recall.

  Cluster purity                      How much unrelated content appears
                                      inside each generated event.

  Event fragmentation                 How often one real event is split
                                      across multiple generated memories.

  Event coverage                      How many eligible photos from a
                                      real event are included in its
                                      memory.

  Timestamp error                     Difference between inferred event
                                      boundaries and trusted reference
                                      boundaries.

  User correction rate                How often users remove, add, split
                                      or merge media.

  Processing cost and latency         Resource cost and time required to
                                      process a library.
  -----------------------------------------------------------------------

Evaluate separately for complete metadata, partial metadata and poor
metadata. Compare against the existing implementation using the same
dataset.

## 14. Recommended implementation sequence

### Phase 1 --- Establish a reliable baseline

-   Add tests for current anniversary, import and semantic algorithms.
-   Build a labelled sample dataset and record baseline grouping
    metrics.
-   Audit timestamp sources, timezone conversions and missing-date
    behaviour.
-   Add structured logs for candidate creation, rejection and selection.

### Phase 2 --- Improve metadata reliability

-   Add capture-time provenance and confidence.
-   Define a consistent normalized timestamp representation.
-   Preserve original local time and source offset when available.
-   Add migrations and compatibility tests.
-   Allow uncertain-time media to be considered by non-temporal signals
    without assigning a false capture date.

### Phase 3 --- Introduce multi-signal candidate retrieval

-   Reuse existing embeddings, semantic labels, GPS and people signals.
-   Retrieve candidate neighbours using several independent signals.
-   Avoid using the fixed eight-hour threshold as the only
    event-discovery mechanism.
-   Keep anniversary discovery intact as a separate memory type.

### Phase 4 --- Implement clustering and refinement

-   Implement multi-signal relationship scoring.
-   Build initial clusters.
-   Add split, merge, outlier and confidence stages.
-   Persist evidence and algorithm version for each generated memory.
-   Run the new algorithm in comparison mode before replacing the
    existing one.

### Phase 5 --- Improve selection and event descriptions

-   Extend the existing representative-photo selection stage.
-   Add quality and visual-diversity considerations.
-   Generate event titles/descriptions only from validated facts.
-   Preserve existing story playback and user state.

### Phase 6 --- Controlled rollout

-   Compare new and old results on the same library.
-   Inspect false merges, false splits and missing events.
-   Enable the new grouping path behind a feature flag.
-   Roll out gradually and retain a fallback to the current curator.
-   Monitor quality, processing cost, user corrections and failure
    rates.

## 15. Compatibility and migration considerations

-   Keep existing memory IDs and `dedupe_key` behaviour stable where
    possible.
-   Version the grouping algorithm so a memory can be traced to the
    logic that created it.
-   Avoid regenerating or deleting all existing memories during schema
    migration.
-   Preserve viewed, dismissed and notified state when rebuilding a
    logical memory.
-   Keep current API responses compatible where possible; add optional
    fields rather than breaking existing consumers.
-   Ensure media deletion still removes membership references safely.
-   Keep the existing React Query and story-viewer flow unless new UI
    requirements justify changes.
-   Provide a fallback path if model inference or embedding retrieval is
    unavailable.
-   Make background jobs idempotent and safe to retry.

## 16. Target outcome

The proposed Memories system should move from primarily rule-driven
grouping toward evidence-based event understanding.

For each memory, it should be able to answer:

1.  **What is the likely event?** A supported category or neutral
    description.
2.  **When did it happen?** A reliable or explicitly uncertain time
    range.
3.  **Where did it happen?** A location only when supported by available
    evidence.
4.  **Which photos belong to it?** A coherent cluster with per-item
    membership confidence.
5.  **Why were they grouped?** Traceable time, location, visual,
    semantic and people/context evidence.
6.  **How should it be presented?** A representative, diverse,
    chronologically ordered story.

The existing PictoPy memory storage, API, frontend cards and story
viewer provide a foundation. The central proposed change is a more
accurate and explainable event-discovery, clustering and refinement
pipeline.
