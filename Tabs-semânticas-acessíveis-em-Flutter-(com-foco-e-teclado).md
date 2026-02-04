Este padrão demonstra como implementar uma navegação por abas
(*tablist*) em Flutter com comportamento semântico robusto, compatível
com leitores de ecrã, navegação por teclado e boas práticas de
acessibilidade.

É o equivalente funcional ao padrão **ARIA Tabs** usado na web
(`tablist`, `tab`, `tabpanel`), mas usando a árvore semântica do
Flutter.

------------------------------------------------------------------------

## Objetivos de acessibilidade

Este exemplo garante:

-   Exposição semântica correta de cada aba como `tab`
-   Indicação de estado ativo (`selected`)
-   Associação clara entre abas e painel de conteúdo (`tabPanel`)
-   Gestão explícita de foco
-   Navegação por teclado previsível
-   Compatibilidade com TalkBack e VoiceOver

------------------------------------------------------------------------

## Comportamento esperado

### Leitores de ecrã anunciam:

> "Perfil, aba, selecionada"

> "Perfil, Conteúdo da aba"

### Teclado:

  Tecla    Ação
  -------- --------------
  ←        Aba anterior
  →        Próxima aba
  Enter    Ativar aba
  Espaço   Ativar aba

------------------------------------------------------------------------

## Exemplo completo em Flutter

``` dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: AccessibleTabs(),
    );
  }
}

class AccessibleTabs extends StatefulWidget {
  const AccessibleTabs({super.key});

  @override
  State<AccessibleTabs> createState() => _AccessibleTabsState();
}

class _AccessibleTabsState extends State<AccessibleTabs> {
  int selectedIndex = 0;

  final List<FocusNode> _focusNodes = List.generate(3, (_) => FocusNode());

  final List<String> labels = ['Início', 'Perfil', 'Definições'];

  void _selectTab(int index) {
    setState(() {
      selectedIndex = index;
    });
    _focusNodes[index].requestFocus();
  }

  @override
  void dispose() {
    for (final node in _focusNodes) {
      node.dispose();
    }
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Tabs semânticas acessíveis')),
      body: Column(
        children: [
          FocusTraversalGroup(
            policy: ReadingOrderTraversalPolicy(),
            child: Shortcuts(
              shortcuts: const {
                LogicalKeySet(LogicalKeyboardKey.arrowRight):
                    NextFocusIntent(),
                LogicalKeySet(LogicalKeyboardKey.arrowLeft):
                    PreviousFocusIntent(),
              },
              child: Actions(
                actions: {
                  NextFocusIntent: CallbackAction<NextFocusIntent>(
                    onInvoke: (_) => FocusScope.of(context).nextFocus(),
                  ),
                  PreviousFocusIntent: CallbackAction<PreviousFocusIntent>(
                    onInvoke: (_) => FocusScope.of(context).previousFocus(),
                  ),
                },
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: List.generate(labels.length, (index) {
                    final bool selected = index == selectedIndex;

                    return Padding(
                      padding: const EdgeInsets.all(8),
                      child: Semantics(
                        role: SemanticsRole.tab,
                        label: labels[index],
                        selected: selected,
                        child: Focus(
                          focusNode: _focusNodes[index],
                          child: InkWell(
                            onTap: () => _selectTab(index),
                            onKey: (node, event) {
                              if (event is RawKeyDownEvent &&
                                  (event.logicalKey ==
                                          LogicalKeyboardKey.enter ||
                                      event.logicalKey ==
                                          LogicalKeyboardKey.space)) {
                                _selectTab(index);
                                return KeyEventResult.handled;
                              }
                              return KeyEventResult.ignored;
                            },
                            child: Container(
                              padding: const EdgeInsets.symmetric(
                                  horizontal: 16, vertical: 12),
                              decoration: BoxDecoration(
                                border: Border(
                                  bottom: BorderSide(
                                    width: 3,
                                    color: selected
                                        ? Colors.blue
                                        : Colors.transparent,
                                  ),
                                ),
                              ),
                              child: Text(
                                labels[index],
                                style: TextStyle(
                                  fontWeight: selected
                                      ? FontWeight.bold
                                      : FontWeight.normal,
                                ),
                              ),
                            ),
                          ),
                        ),
                      ),
                    );
                  }),
                ),
              ),
            ),
          ),
          const SizedBox(height: 40),
          Expanded(
            child: Semantics(
              role: SemanticsRole.tabPanel,
              label: 'Conteúdo da aba ${labels[selectedIndex]}',
              child: Center(
                child: Text(
                  'Conteúdo: ${labels[selectedIndex]}',
                  style: const TextStyle(fontSize: 24),
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

------------------------------------------------------------------------

## Mapeamento conceptual ARIA ↔ Flutter

  Web (ARIA)         Flutter
  ------------------ ---------------------------
  tablist            Row + FocusTraversalGroup
  tab                SemanticsRole.tab
  aria-selected      selected
  tabpanel           SemanticsRole.tabPanel
  arrow navigation   Shortcuts + Focus

------------------------------------------------------------------------

## Armadilhas comuns

-   Construir tabs só com GestureDetector
-   Não expor estado selecionado
-   Ignorar foco
-   Ordem de navegação inconsistente
-   Ícones sem label acessível

------------------------------------------------------------------------

## Referências

-   Flutter Accessibility Overview:
    https://docs.flutter.dev/ui/accessibility\
-   SemanticsRole API:
    https://api.flutter.dev/flutter/dart-ui/SemanticsRole.html\
-   TPGi -- Mobile Tabs Accessibility in Flutter:
    https://www.tpgi.com/mobile-tabs-part-3-flutter/
-   WAI-ARIA Tabs Pattern:
    https://www.w3.org/WAI/ARIA/apg/patterns/tabs/
