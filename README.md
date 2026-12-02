# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by: Ahamed Subash M 
Registeration Number : 212224220109
*/
```
MainActivity.java
```java
package com.example.proximitysensorapp;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);

        // Get the SensorManager service
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
        // Get the proximity sensor (default)
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);

            // Check if the device has a proximity sensor
            if (proximitySensor == null) {
                tvStatus.setText(R.string.no_proximity_sensor);
                Toast.makeText(this, R.string.no_proximity_sensor_toast, Toast.LENGTH_LONG).show();
            } else {
                tvStatus.setText(R.string.proximity_sensor_ready);
            }
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        // Register the listener when app is in foreground
        if (proximitySensor != null) {
            sensorManager.registerListener(this, proximitySensor, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        // Unregister to save battery when app is in background
        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        // When proximity sensor value changes
        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {
            float distance = event.values[0];
            // Maximum range value means "far" (no object near)
            float maxRange = proximitySensor.getMaximumRange();

            if (distance < maxRange) {
                // Near
                tvStatus.setText(getString(R.string.object_near, distance));
                getWindow().getDecorView().setBackgroundColor(
                        ContextCompat.getColor(this, android.R.color.holo_red_dark));
            } else {
                // Far
                tvStatus.setText(getString(R.string.object_far, distance));
                getWindow().getDecorView().setBackgroundColor(
                        ContextCompat.getColor(this, android.R.color.holo_green_dark));
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not needed for this app, but required by the interface
    }
}
```
activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/proximity_sensor_title"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginBottom="40dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/waiting_for_sensor_data"
        android:textSize="22sp"
        android:gravity="center"/>

</LinearLayout>
```
## OUTPUT

<img width="1535" height="858" alt="Screenshot 2026-12-02 111842" src="https://github.com/user-attachments/assets/a9894edd-5756-48a1-95d2-15013f7393d1" />



## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
