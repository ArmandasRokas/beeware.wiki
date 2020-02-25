## Graph fixes

- Man kan ekstrakte zoom level

```
    ViewPortHandler viewPortHandler = myChart.getViewPortHandler();
    float scaleX = viewPortHandler.getScaleX();
    float scaleY = viewPortHandler.getScaleY();
```

- Hvis man vælger et år og når en værdi kommer under f.eks. 3 så behandle data så der er kun pointer i middag tilbage. 

```java
 implements OnChartGestureListener

@Override
    public void onChartScale(MotionEvent me, float scaleX, float scaleY) {
        ViewPortHandler viewPortHandler = lineChart.getViewPortHandler();
        float currScaleX = viewPortHandler.getScaleX();
        float currScaleY = viewPortHandler.getScaleY();
        System.out.println("Zoom level " + currScaleX +  " " + currScaleY);
    }
```

