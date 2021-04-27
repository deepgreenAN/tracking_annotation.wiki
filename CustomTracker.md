# カスタムトラッカー
以下はKCFトラッカーの名前を変えたものである．
(trackers/opencv_tracker.py)
```python
import cv2

class CustomTracker:
    def __init__(self):
        self.tracker = cv2.TrackerKCF_create()
        
    def set_bbox(self, image, xyxy_dict=None, polygon_list=None):
        """
        image: ndarray 
          height,width,3
        xyxy_dict: dict
          {"x1":左上点のx,"y1":左上点のy,"x2":右下点のx,"y2":右下点のy}
        polygon_list: list of dict
          [{"x":x座標,"y":y座標},{"x":x座標,"y":y座標},{"x":x座標,"y":y座標},...]
        """
        if xyxy_dict is None:
            raise Exception("SiameseMaskTracker set_bbox need xyxy_dict")
        x1 = xyxy_dict["x1"]
        y1 = xyxy_dict["y1"]
        x2 = xyxy_dict["x2"]
        y2 = xyxy_dict["y2"]
        w = x2-x1
        h = y2-y1
        
        self.tracker.init(image, (x1,y1,w,h))
        
    def get_bbox(self, image):
        """
        parameters
        ----------
        image: ndarray 
          height,width,3   
        
        return
        ------
        out_dict: dict
          {"bbox_dict":xyxy_dict, "polygon":polygon_list} set_bboxの引数と同じ形式
        """
        success, xywh_bbox = self.tracker.update(image)
        
        if success:
            xyxy_dict = {"x1":int(xywh_bbox[0]),
                         "y1":int(xywh_bbox[1]),
                         "x2":int(xywh_bbox[0]+xywh_bbox[2]),
                         "y2":int(xywh_bbox[1]+xywh_bbox[3])
                        }
        else:
            xyxy_dict = None    
        
        out_dict = {"bbox_dict":xyxy_dict, "polygon":None}
        return out_dict
```
上記のように引数・返り値のうち必要のないものはNoneで指定する．次に`/tracker_factory.py`を以下のように変更する(もちろん適切にimportする)．
```python
tracker_symbols = [
  "SiamMask",
  "SiamMaskV2",
  "SiamRPN",
  "CSRT",
  "KCF",
  "Custom"
]
```
```python
def factory(symbol_str, is_cpu=True):
  if symbol_str not in tracker_symbols:
    raise Exception("tracker must be in {}".format(tracker_symbols))

  if symbol_str=="SiamMask":
    return SiamMaskTracker(is_cpu=is_cpu)
  elif symbol_str=="SiamMaskV2":
    return SiamMaskTrackerV2(is_cpu=is_cpu)
  elif symbol_str=="SiamRPN":
    return SiamRPNTracker(is_cpu=is_cpu)
  elif symbol_str=="CSRT":
    return CSRTTracker()
  elif symbol_str=="KCF":
    return KCFTracker()
  elif symbol_str=="Custom":
    return CustomTracker()
```
この変更によって，option画面で変更ができるようになる．デフォルトを変更したい場合は`app_config.py`を以下のように変更する．
```python
class Config:
  def __init__(self):
    self.make_video = False
    self.is_cpu = True
    self.tracker = factory("Custom", self.is_cpu)
```