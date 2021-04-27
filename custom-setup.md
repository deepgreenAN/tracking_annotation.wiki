# 部分的なインストールを行う場合
`tracker_factory.py`を変更すればよい．`SiamMask`に依存するトラッカーは`trackers.siamese_mask_tracker`に，`pysot`に依存するトラッカーは`trackers.pysot_trackers`で定義しているので，
例えば`pysot`をインストールしたくない場合以下のようにコメントアウトすればよい
(tracker_factory.py)
```python
from trackers.opencv_tracker import CSRTTracker, KCFTracker
#from trackers.pysot_trackers import SiamMaskTrackerV2, SiamRPNTracker
from trackers.siamese_mask_tracker import SiamMaskTracker

tracker_symbols = [
  "SiamMask",
  #"SiamMaskV2",
  #"SiamRPN",
  "CSRT",
  "KCF",
]
```