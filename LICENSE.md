

---

### `lib/main.dart`
```dart
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';

void main() {
  runApp(CinePlusApp());
}

class CinePlusApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'CinePlus AR',
      theme: ThemeData.dark().copyWith(
        primaryColor: Colors.orangeAccent,
        scaffoldBackgroundColor: Colors.black,
      ),
      home: HomeScreen(),
    );
  }
}
```

---

### `lib/screens/home_screen.dart`
```dart
import 'package:flutter/material.dart';
import 'movies_screen.dart';
import 'channels_screen.dart';
import 'profile_screen.dart';

class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _selectedIndex = 0;

  final List<Widget> _screens = [
    MoviesScreen(),
    ChannelsScreen(),
    ProfileScreen(),
  ];

  void _onItemTapped(int index) {
    setState(() {
      _selectedIndex = index;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('CinePlus AR')),
      body: _screens[_selectedIndex],
      bottomNavigationBar: BottomNavigationBar(
        backgroundColor: Colors.black,
        selectedItemColor: Colors.orangeAccent,
        unselectedItemColor: Colors.grey,
        currentIndex: _selectedIndex,
        onTap: _onItemTapped,
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.movie), label: 'Películas'),
          BottomNavigationBarItem(icon: Icon(Icons.tv), label: 'Canales'),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Perfil'),
        ],
      ),
    );
  }
}
```

---

### `lib/screens/movies_screen.dart`
```dart
import 'package:flutter/material.dart';

class MoviesScreen extends StatelessWidget {
  final List<String> movies = [
    'El secreto de sus ojos',
    'Relatos salvajes',
    'Nueve reinas',
    'Metegol',
  ];

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: movies.length,
      itemBuilder: (context, index) {
        return ListTile(
          leading: Icon(Icons.movie, color: Colors.orangeAccent),
          title: Text(movies[index]),
          subtitle: Text('Disponible en plataformas legales'),
        );
      },
    );
  }
}
```

---

### `lib/screens/channels_screen.dart`
```dart
import 'package:flutter/material.dart';

class ChannelsScreen extends StatelessWidget {
  final List<String> channels = [
    'TV Pública',
    'Encuentro',
    'DeporTV',
    'Canal 9',
  ];

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: channels.length,
      itemBuilder: (context, index) {
        return ListTile(
          leading: Icon(Icons.live_tv, color: Colors.orangeAccent),
          title: Text(channels[index]),
          subtitle: Text('Transmisión oficial disponible'),
        );
      },
    );
  }
}
```

---

### `lib/screens/profile_screen.dart`
```dart
import 'package:flutter/material.dart';

class ProfileScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Center(
      child: Text(
        'Configuración de usuario',
        style: TextStyle(fontSize: 18, color: Colors.white),
      ),
    );
  }
}
```

---

### `pubspec.yaml`
```yaml
name: cineplus_ar
description: Aplicación legal de streaming argentino
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: ">=2.17.0 <3.0.0"

dependencies:
  flutter:
    sdk: flutter

flutter:
  uses-material-design: true
