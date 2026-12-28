# jackk-0
 import 'dart:async';
import 'dart:math';

import 'package:flutter/material.dart';

void main() {
  runApp(const TapRushApp());
}

class TapRushApp extends StatelessWidget {
  const TapRushApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Tap Rush',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF6750A4),
          brightness: Brightness.dark,
        ),
      ),
      home: const GameScreen(),
    );
  }
}

enum GameState { ready, playing, finished }

class GameScreen extends StatefulWidget {
  const GameScreen({super.key});

  @override
  State<GameScreen> createState() => _GameScreenState();
}

class _GameScreenState extends State<GameScreen> {
  static const gameDuration = 30;
  static const targetSize = 72.0;

  final Random _random = Random();
  GameState _gameState = GameState.ready;
  int _score = 0;
  int _timeLeft = gameDuration;
  int _misses = 0;
  Offset _targetPosition = const Offset(0.5, 0.42);
  Timer? _gameTimer;

  void _startGame() {
    _gameTimer?.cancel();
    setState(() {
      _gameState = GameState.playing;
      _score = 0;
      _timeLeft = gameDuration;
      _misses = 0;
      _moveTarget();
    });

    _gameTimer = Timer.periodic(const Duration(seconds: 1), (timer) {
      setState(() => _timeLeft -= 1);
      if (_timeLeft <= 0) {
        timer.cancel();
        setState(() => _gameState = GameState.finished);
      }
    });
  }

  void _moveTarget() {
    _targetPosition = Offset(
      0.12 + _random.nextDouble() * 0.76,
      0.16 + _random.nextDouble() * 0.66,
    );
  }

  void _hitTarget() {
    if (_gameState != GameState.playing) return;
    setState(() {
      _score += 10;
      _moveTarget();
    });
  }

  void _registerMiss() {
    if (_gameState != GameState.playing) return;
    setState(() {
      _misses += 1;
      if (_misses >= 5) {
        _gameTimer?.cancel();
        _gameState = GameState.finished;
      }
    });
  }

  @override
  void dispose() {
    _gameTimer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: GestureDetector(
        behavior: HitTestBehavior.opaque,
        onTap: _registerMiss,
        child: Stack(
          children: [
            Container(
              decoration: const BoxDecoration(
                gradient: LinearGradient(
                  begin: Alignment.topLeft,
                  end: Alignment.bottomRight,
                  colors: [Color(0xFF19123A), Color(0xFF351F64)],
                ),
              ),
            ),
            SafeArea(
              child: Column(
                children: [
                  Padding(
                    padding: const EdgeInsets.fromLTRB(20, 12, 20, 8),
                    child: Row(
                      mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      children: [
                        _Stat(label: 'SCORE', value: '$_score'),
                        const Text(
                          'TAP RUSH',
                          style: TextStyle(
                            fontWeight: FontWeight.w900,
                            letterSpacing: 2,
                          ),
                        ),
                        _Stat(label: 'TIME', value: '$_timeLeft'),
                      ],
                    ),
                  ),
                  const Divider(color: Colors.white12),
                  Expanded(
                    child: LayoutBuilder(
                      builder: (context, constraints) {
                        final targetLeft =
                            constraints.maxWidth * _targetPosition.dx -
                                targetSize / 2;
                        final targetTop =
                            constraints.maxHeight * _targetPosition.dy -
                                targetSize / 2;

                        return Stack(
                          children: [
                            if (_gameState == GameState.playing)
                              Positioned(
                                left: targetLeft,
                                top: targetTop,
                                child: GestureDetector(
                                  onTap: _hitTarget,
                                  child: Container(
                                    width: targetSize,
                                    height: targetSize,
                                    decoration: BoxDecoration(
                                      shape: BoxShape.circle,
                                      color: const Color(0xFFFFB703),
                                      boxShadow: [
                                        BoxShadow(
                                          color: const Color(0xFFFFB703)
                                              .withOpacity(0.55),
                                          blurRadius: 18,
                                          spreadRadius: 4,
                                        ),
                                      ],
                                    ),
                                    child: const Icon(
                                      Icons.bolt,
                                      color: Color(0xFF351F64),
                                      size: 38,
                                    ),
                                  ),
                                ),
                              ),
                            if (_gameState == GameState.ready)
                              _ReadyPanel(onStart: _startGame),
                            if (_gameState == GameState.finished)
                              _FinishedPanel(
                                score: _score,
                                onRetry: _startGame,
                              ),
                          ],
                        );
                      },
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _Stat extends StatelessWidget {
  const _Stat({required this.label, required this.value});

  final String label;
  final String value;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text(
          label,
          style: const TextStyle(
            color: Colors.white54,
            fontSize: 11,
            fontWeight: FontWeight.w700,
          ),
        ),
        Text(
          value,
          style: const TextStyle(
            fontSize: 24,
            fontWeight: FontWeight.w900,
          ),
        ),
      ],
    );
  }
}

class _ReadyPanel extends StatelessWidget {
  const _ReadyPanel({required this.onStart});

  final VoidCallback onStart;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          const Icon(Icons.touch_app, size: 84, color: Color(0xFFFFB703)),
          const SizedBox(height: 18),
          const Text(
            'HIT THE TARGET',
            style: TextStyle(fontSize: 28, fontWeight: FontWeight.w900),
          ),
          const SizedBox(height: 8),
          const Text(
            '30 seconds. Five misses ends the run.',
            style: TextStyle(color: Colors.white70),
          ),
          const SizedBox(height: 24),
          FilledButton.icon(
            onPressed: onStart,
            icon: const Icon(Icons.play_arrow),
            label: const Text('START'),
          ),
        ],
      ),
    );
  }
}

class _FinishedPanel extends StatelessWidget {
  const _FinishedPanel({required this.score, required this.onRetry});

  final int score;
  final VoidCallback onRetry;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Card(
        margin: const EdgeInsets.all(32),
        child: Padding(
          padding: const EdgeInsets.all(28),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'TIME!',
                style: TextStyle(
                  color: Color(0xFFFFB703),
                  fontSize: 18,
                  fontWeight: FontWeight.w900,
                  letterSpacing: 2,
              ),
              ),
              const SizedBox(height: 8),
              Text(
                '$score',
                style: const TextStyle(
                  fontSize: 54,
                  fontWeight: FontWeight.w900,
                ),
              ),
              const Text('FINAL SCORE'),
              const SizedBox(height: 20),
              FilledButton.icon(
                onPressed: onRetry,
                icon: const Icon(Icons.refresh),
                label: const Text('PLAY AGAIN'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

