main.activity

package com.example.musiclibrary;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;
import java.util.ArrayList;
import java.util.List;

public class MainActivity extends AppCompatActivity {

    private RecyclerView recyclerView;
    private SongAdapter songAdapter;
    private List<SongCategory> songCategories;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        recyclerView = findViewById(R.id.recyclerView);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));

        songCategories = new ArrayList<>();
        loadSongs();

        songAdapter = new SongAdapter(songCategories);
        recyclerView.setAdapter(songAdapter);
    }

    private void loadSongs() {
        List<String> classicalSongs = new ArrayList<>();
        classicalSongs.add("Beethoven - Symphony No.5");
        classicalSongs.add("Mozart - Eine kleine Nachtmusik");
        classicalSongs.add("Bach - Toccata and Fugue");

        List<String> melodySongs = new ArrayList<>();
        melodySongs.add("Yanni - One Man’s Dream");
        melodySongs.add("Kenny G - Songbird");
        melodySongs.add("Enya - Only Time");

        songCategories.add(new SongCategory("Classical", classicalSongs));
        songCategories.add(new SongCategory("Melodies", melodySongs));
    }
}

xml

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:background="#FFFFFF"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/appTitle"
        android:text="🎵 Music Library"
        android:textSize="22sp"
        android:textStyle="bold"
        android:gravity="center"
        android:padding="16dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textColor="#000000"/>

    <RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:padding="8dp"/>
</LinearLayout>
