design memo.

  * Mode Transition
    ![ModeTransition](Design/IMG_20130620_125526~01.jpg)
  * Gesture GridView
    ![GestureGridView](Design/IMG_20130620_125606~01.jpg)
  * InputMethodLayout
    ![InputMethodLayout](Design/IMG_20130620_125619~01.jpg)
  * Charcode Mode Transition
    ![CharcodeModeTransition](Design/IMG_20130620_125626~01.jpg)
    * GestureDetector  
      http://developer.android.com/reference/android/view/GestureDetector.html
```Java
interface GestureDetector.OnGestureListener {
    boolean onSingleTapUp(MotionEvent e);
    void onLongPress(MotionEvent e);
    boolean onFling(MotionEvent e1, MotionEvent e2, float velocityX, float velocityY);
}
```
    * PopupWindow  
      http://developer.android.com/reference/android/widget/PopupWindow.html
  * Mushroom
    ![Mushroom](Design/IMG_20130620_125634~01.jpg)
