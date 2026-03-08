В этом спринте мы реализуем переключение между светлой и темной темой приложения с сохранением выбора пользователя.

## 1. Установка дополнительных зависимостей

```bash
npm install react-native-vector-icons
npm install @react-native-async-storage/async-storage
npm install react-native-safe-area-context
npm install react-native-screens
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-gesture-handler
npm install react-native-paper

# Для iOS
cd ios && pod install && cd ..
```

## 2. Создание контекста для управления темой

**src/contexts/ThemeContext.tsx:**
```tsx
import React, { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { useColorScheme } from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

export type ThemeMode = 'light' | 'dark' | 'system';

interface ThemeColors {
    primary: string;
    primaryLight: string;
    primaryDark: string;
    secondary: string;
    background: string;
    surface: string;
    surfaceLight: string;
    text: string;
    textSecondary: string;
    textHint: string;
    border: string;
    error: string;
    success: string;
    warning: string;
    info: string;
    card: string;
    divider: string;
    icon: string;
    iconActive: string;
    shadow: string;
}

export interface ThemeContextType {
    mode: ThemeMode;
    isDark: boolean;
    colors: ThemeColors;
    toggleTheme: () => void;
    setMode: (mode: ThemeMode) => void;
}

const lightColors: ThemeColors = {
    primary: '#3f51b5',
    primaryLight: '#757de8',
    primaryDark: '#002984',
    secondary: '#f50057',
    background: '#f5f5f5',
    surface: '#ffffff',
    surfaceLight: '#fafafa',
    text: '#333333',
    textSecondary: '#666666',
    textHint: '#999999',
    border: '#e0e0e0',
    error: '#f44336',
    success: '#4caf50',
    warning: '#ff9800',
    info: '#2196f3',
    card: '#ffffff',
    divider: '#f0f0f0',
    icon: '#666666',
    iconActive: '#3f51b5',
    shadow: '#000000',
};

const darkColors: ThemeColors = {
    primary: '#90caf9',
    primaryLight: '#e3f2fd',
    primaryDark: '#42a5f5',
    secondary: '#f48fb1',
    background: '#121212',
    surface: '#1e1e1e',
    surfaceLight: '#2d2d2d',
    text: '#ffffff',
    textSecondary: '#b0b0b0',
    textHint: '#808080',
    border: '#333333',
    error: '#f44336',
    success: '#4caf50',
    warning: '#ff9800',
    info: '#2196f3',
    card: '#2d2d2d',
    divider: '#404040',
    icon: '#b0b0b0',
    iconActive: '#90caf9',
    shadow: '#000000',
};

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export const useTheme = () => {
    const context = useContext(ThemeContext);
    if (!context) {
        throw new Error('useTheme must be used within a ThemeProvider');
    }
    return context;
};

interface ThemeProviderProps {
    children: ReactNode;
}

export const ThemeProvider: React.FC<ThemeProviderProps> = ({ children }) => {
    const systemColorScheme = useColorScheme();
    const [mode, setMode] = useState<ThemeMode>('system');
    const [isDark, setIsDark] = useState(false);

    // Загрузка сохраненной темы
    useEffect(() => {
        loadThemeMode();
    }, []);

    const loadThemeMode = async () => {
        try {
            const savedMode = await AsyncStorage.getItem('themeMode');
            if (savedMode && (savedMode === 'light' || savedMode === 'dark' || savedMode === 'system')) {
                setMode(savedMode as ThemeMode);
            }
        } catch (error) {
            console.error('Error loading theme mode:', error);
        }
    };

    // Обновление темы при изменении mode или системной темы
    useEffect(() => {
        saveThemeMode(mode);
        
        if (mode === 'system') {
            setIsDark(systemColorScheme === 'dark');
        } else {
            setIsDark(mode === 'dark');
        }
    }, [mode, systemColorScheme]);

    const saveThemeMode = async (newMode: ThemeMode) => {
        try {
            await AsyncStorage.setItem('themeMode', newMode);
        } catch (error) {
            console.error('Error saving theme mode:', error);
        }
    };

    const toggleTheme = () => {
        if (mode === 'system') {
            setMode(isDark ? 'light' : 'dark');
        } else {
            setMode(isDark ? 'light' : 'dark');
        }
    };

    const colors = isDark ? darkColors : lightColors;

    return (
        <ThemeContext.Provider
            value={{
                mode,
                isDark,
                colors,
                toggleTheme,
                setMode,
            }}
        >
            {children}
        </ThemeContext.Provider>
    );
};
```

## 3. Создание компонента ThemeToggle

**src/components/ThemeToggle.tsx**
```tsx
import React, { useEffect, useRef } from 'react';
import {
    TouchableOpacity,
    StyleSheet,
    Animated,
    View,
    Text
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useTheme } from '../contexts/ThemeContext';

interface ThemeToggleProps {
    size?: 'small' | 'medium' | 'large';
    showLabel?: boolean;
    onPress?: () => void;
}

export const ThemeToggle: React.FC<ThemeToggleProps> = ({
    size = 'medium',
    showLabel = false,
    onPress
}) => {
    const { isDark, toggleTheme, colors } = useTheme();
    const rotateAnim = useRef(new Animated.Value(0)).current;

    useEffect(() => {
        Animated.spring(rotateAnim, {
            toValue: isDark ? 1 : 0,
            useNativeDriver: true,
            friction: 8,
        }).start();
    }, [isDark]);

    const spin = rotateAnim.interpolate({
        inputRange: [0, 1],
        outputRange: ['0deg', '360deg'],
    });

    const getSize = () => {
        switch (size) {
            case 'small':
                return 32;
            case 'medium':
                return 40;
            case 'large':
                return 48;
            default:
                return 40;
        }
    };

    const getIconSize = () => {
        switch (size) {
            case 'small':
                return 18;
            case 'medium':
                return 22;
            case 'large':
                return 26;
            default:
                return 22;
        }
    };

    const buttonSize = getSize();
    const iconSize = getIconSize();

    const handlePress = () => {
        toggleTheme();
        onPress?.();
    };

    const buttonContent = (
        <Animated.View style={{ transform: [{ rotate: spin }] }}>
            <Icon
                name={isDark ? 'light-mode' : 'dark-mode'}
                size={iconSize}
                color={colors.primary}
            />
        </Animated.View>
    );

    if (showLabel) {
        return (
            <TouchableOpacity
                style={[styles.containerWithLabel, { borderColor: colors.border }]}
                onPress={handlePress}
                activeOpacity={0.7}
            >
                {buttonContent}
                <Text style={[styles.label, { color: colors.textSecondary }]}>
                    {isDark ? 'Темная тема' : 'Светлая тема'}
                </Text>
            </TouchableOpacity>
        );
    }

    return (
        <TouchableOpacity
            style={[
                styles.container,
                {
                    width: buttonSize,
                    height: buttonSize,
                    borderRadius: buttonSize / 2,
                }
            ]}
            onPress={handlePress}
            activeOpacity={0.7}
        >
            {buttonContent}
        </TouchableOpacity>
    );
};

const styles = StyleSheet.create({
    container: {
        justifyContent: 'center',
        alignItems: 'center',
    },
    containerWithLabel: {
        flexDirection: 'row',
        alignItems: 'center',
        paddingVertical: 8,
        paddingHorizontal: 12,
        borderWidth: 1,
        borderRadius: 20,
        gap: 8,
    },
    label: {
        fontSize: 14,
        fontWeight: '500',
    },
});
```

## 4. Создание компонента ThemeSettings

**src/components/ThemeSettings.tsx**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    ScrollView,
    TouchableOpacity,
    Modal,
    Switch
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useTheme, ThemeMode } from '../contexts/ThemeContext';

interface ThemeSettingsProps {
    visible: boolean;
    onClose: () => void;
}

export const ThemeSettings: React.FC<ThemeSettingsProps> = ({ visible, onClose }) => {
    const { mode, setMode, isDark, colors } = useTheme();
    const [followSystem, setFollowSystem] = useState(mode === 'system');

    const handleModeChange = (newMode: ThemeMode) => {
        setMode(newMode);
        setFollowSystem(newMode === 'system');
    };

    const handleSystemChange = (value: boolean) => {
        setFollowSystem(value);
        if (value) {
            setMode('system');
        }
    };

    return (
        <Modal
            visible={visible}
            transparent
            animationType="slide"
            onRequestClose={onClose}
        >
            <View style={[styles.overlay, { backgroundColor: 'rgba(0,0,0,0.5)' }]}>
                <View style={[styles.modal, { backgroundColor: colors.surface }]}>
                    <View style={[styles.header, { borderBottomColor: colors.divider }]}>
                        <Text style={[styles.title, { color: colors.text }]}>
                            Настройки темы
                        </Text>
                        <TouchableOpacity onPress={onClose}>
                            <Icon name="close" size={24} color={colors.textSecondary} />
                        </TouchableOpacity>
                    </View>

                    <ScrollView style={styles.content}>
                        {/* Предпросмотр темы */}
                        <View style={[styles.previewCard, { backgroundColor: colors.card }]}>
                            <View style={[styles.previewIcon, { backgroundColor: colors.primaryLight }]}>
                                <Icon
                                    name={isDark ? 'dark-mode' : 'light-mode'}
                                    size={32}
                                    color={colors.primary}
                                />
                            </View>
                            <View>
                                <Text style={[styles.previewTitle, { color: colors.text }]}>
                                    {isDark ? 'Темная тема' : 'Светлая тема'}
                                </Text>
                                <Text style={[styles.previewSubtitle, { color: colors.textSecondary }]}>
                                    Текущий режим: {mode === 'system' ? 'системный' : mode === 'dark' ? 'темный' : 'светлый'}
                                </Text>
                            </View>
                        </View>

                        {/* Системная тема */}
                        <View style={[styles.optionCard, { backgroundColor: colors.card }]}>
                            <View style={styles.optionHeader}>
                                <View style={styles.optionTitleContainer}>
                                    <Icon name="settings-suggest" size={20} color={colors.primary} />
                                    <Text style={[styles.optionTitle, { color: colors.text }]}>
                                        Системная тема
                                    </Text>
                                </View>
                                <Switch
                                    value={followSystem}
                                    onValueChange={handleSystemChange}
                                    trackColor={{ false: colors.border, true: colors.primary }}
                                    thumbColor={colors.surface}
                                />
                            </View>
                            <Text style={[styles.optionDescription, { color: colors.textSecondary }]}>
                                Автоматически следовать системным настройкам темы
                            </Text>
                        </View>

                        {/* Ручной выбор темы */}
                        {!followSystem && (
                            <View style={[styles.optionsContainer, { backgroundColor: colors.card }]}>
                                <TouchableOpacity
                                    style={[
                                        styles.optionItem,
                                        { borderBottomColor: colors.divider },
                                        mode === 'light' && [styles.optionSelected, { backgroundColor: colors.primaryLight }]
                                    ]}
                                    onPress={() => handleModeChange('light')}
                                >
                                    <View style={styles.optionItemContent}>
                                        <Icon
                                            name="light-mode"
                                            size={20}
                                            color={mode === 'light' ? colors.primary : colors.textSecondary}
                                        />
                                        <Text
                                            style={[
                                                styles.optionItemText,
                                                { color: mode === 'light' ? colors.primary : colors.text }
                                            ]}
                                        >
                                            Светлая тема
                                        </Text>
                                    </View>
                                    {mode === 'light' && (
                                        <Icon name="check" size={20} color={colors.primary} />
                                    )}
                                </TouchableOpacity>

                                <TouchableOpacity
                                    style={[
                                        styles.optionItem,
                                        mode === 'dark' && [styles.optionSelected, { backgroundColor: colors.primaryLight }]
                                    ]}
                                    onPress={() => handleModeChange('dark')}
                                >
                                    <View style={styles.optionItemContent}>
                                        <Icon
                                            name="dark-mode"
                                            size={20}
                                            color={mode === 'dark' ? colors.primary : colors.textSecondary}
                                        />
                                        <Text
                                            style={[
                                                styles.optionItemText,
                                                { color: mode === 'dark' ? colors.primary : colors.text }
                                            ]}
                                        >
                                            Темная тема
                                        </Text>
                                    </View>
                                    {mode === 'dark' && (
                                        <Icon name="check" size={20} color={colors.primary} />
                                    )}
                                </TouchableOpacity>
                            </View>
                        )}

                        {/* Цветовая схема */}
                        <View style={[styles.colorsCard, { backgroundColor: colors.card }]}>
                            <Text style={[styles.colorsTitle, { color: colors.text }]}>
                                Цветовая схема
                            </Text>
                            <View style={styles.colorPalette}>
                                <View style={[styles.colorItem, { backgroundColor: colors.primary }]}>
                                    <Text style={styles.colorLabel}>Primary</Text>
                                </View>
                                <View style={[styles.colorItem, { backgroundColor: colors.secondary }]}>
                                    <Text style={styles.colorLabel}>Secondary</Text>
                                </View>
                                <View style={[styles.colorItem, { backgroundColor: colors.success }]}>
                                    <Text style={styles.colorLabel}>Success</Text>
                                </View>
                                <View style={[styles.colorItem, { backgroundColor: colors.warning }]}>
                                    <Text style={styles.colorLabel}>Warning</Text>
                                </View>
                                <View style={[styles.colorItem, { backgroundColor: colors.error }]}>
                                    <Text style={styles.colorLabel}>Error</Text>
                                </View>
                            </View>
                        </View>

                        {/* Информация */}
                        <View style={[styles.infoCard, { backgroundColor: colors.info + '20' }]}>
                            <Icon name="info" size={20} color={colors.info} />
                            <Text style={[styles.infoText, { color: colors.info }]}>
                                Тема сохраняется в памяти устройства и восстанавливается при перезапуске приложения.
                            </Text>
                        </View>
                    </ScrollView>

                    <View style={[styles.footer, { borderTopColor: colors.divider }]}>
                        <TouchableOpacity
                            style={[styles.button, { backgroundColor: colors.primary }]}
                            onPress={onClose}
                        >
                            <Text style={[styles.buttonText, { color: '#fff' }]}>Готово</Text>
                        </TouchableOpacity>
                    </View>
                </View>
            </View>
        </Modal>
    );
};

const styles = StyleSheet.create({
    overlay: {
        flex: 1,
        justifyContent: 'flex-end',
    },
    modal: {
        borderTopLeftRadius: 20,
        borderTopRightRadius: 20,
        maxHeight: '90%',
    },
    header: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        padding: 16,
        borderBottomWidth: 1,
    },
    title: {
        fontSize: 18,
        fontWeight: '600',
    },
    content: {
        padding: 16,
    },
    previewCard: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 16,
        borderRadius: 12,
        marginBottom: 16,
    },
    previewIcon: {
        width: 48,
        height: 48,
        borderRadius: 24,
        justifyContent: 'center',
        alignItems: 'center',
        marginRight: 12,
    },
    previewTitle: {
        fontSize: 16,
        fontWeight: '600',
        marginBottom: 4,
    },
    previewSubtitle: {
        fontSize: 12,
    },
    optionCard: {
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
    },
    optionHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        marginBottom: 8,
    },
    optionTitleContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 8,
    },
    optionTitle: {
        fontSize: 14,
        fontWeight: '500',
    },
    optionDescription: {
        fontSize: 12,
        marginLeft: 28,
    },
    optionsContainer: {
        borderRadius: 12,
        marginBottom: 16,
        overflow: 'hidden',
    },
    optionItem: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        padding: 16,
        borderBottomWidth: 1,
    },
    optionItemContent: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 12,
    },
    optionItemText: {
        fontSize: 14,
    },
    optionSelected: {
        backgroundColor: 'rgba(63, 81, 181, 0.1)',
    },
    colorsCard: {
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
    },
    colorsTitle: {
        fontSize: 14,
        fontWeight: '500',
        marginBottom: 12,
    },
    colorPalette: {
        flexDirection: 'row',
        flexWrap: 'wrap',
        gap: 8,
    },
    colorItem: {
        width: 60,
        height: 60,
        borderRadius: 8,
        justifyContent: 'flex-end',
        alignItems: 'center',
        padding: 4,
    },
    colorLabel: {
        color: '#fff',
        fontSize: 8,
        fontWeight: '500',
        textShadowColor: 'rgba(0,0,0,0.5)',
        textShadowOffset: { width: 0, height: 1 },
        textShadowRadius: 2,
    },
    infoCard: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 12,
        borderRadius: 8,
        marginBottom: 16,
        gap: 8,
    },
    infoText: {
        flex: 1,
        fontSize: 12,
    },
    footer: {
        padding: 16,
        borderTopWidth: 1,
    },
    button: {
        padding: 14,
        borderRadius: 8,
        alignItems: 'center',
    },
    buttonText: {
        fontSize: 14,
        fontWeight: '600',
    },
});
```

## 5. Обновление компонента Header с переключателем темы

**src/components/Header.tsx**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    SafeAreaView,
    Platform,
    StatusBar,
    Modal
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';
import { useTheme } from '../contexts/ThemeContext';
import { ThemeToggle } from './ThemeToggle';
import { ThemeSettings } from './ThemeSettings';

interface HeaderProps {
    navigation: any;
    showBack?: boolean;
    title: string;
}

const Header: React.FC<HeaderProps> = ({ navigation, showBack, title }) => {
    const { currentUser, logout } = useAuth();
    const { colors } = useTheme();
    const [menuVisible, setMenuVisible] = useState(false);
    const [themeSettingsVisible, setThemeSettingsVisible] = useState(false);

    const handleLogout = async () => {
        setMenuVisible(false);
        await logout();
        navigation.replace('Auth');
    };

    const handleProfilePress = () => {
        setMenuVisible(false);
        if (currentUser) {
            navigation.navigate('Profile', { userId: currentUser.id });
        }
    };

    const handleEditPress = () => {
        setMenuVisible(false);
        if (currentUser) {
            navigation.navigate('Edit', { userId: currentUser.id });
        }
    };

    const handleSettingsPress = () => {
        setMenuVisible(false);
        setThemeSettingsVisible(true);
    };

    return (
        <SafeAreaView style={[styles.safeArea, { backgroundColor: colors.primary }]}>
            <View style={styles.header}>
                <View style={styles.leftContainer}>
                    {showBack ? (
                        <TouchableOpacity
                            onPress={() => navigation.goBack()}
                            style={styles.iconButton}
                        >
                            <Icon name="arrow-back" size={24} color="#fff" />
                        </TouchableOpacity>
                    ) : null}
                    <Text style={[styles.title, { color: '#fff' }]}>{title}</Text>
                </View>

                <View style={styles.rightContainer}>
                    <TouchableOpacity
                        onPress={() => navigation.navigate('Home')}
                        style={styles.iconButton}
                    >
                        <Icon name="home" size={24} color="#fff" />
                    </TouchableOpacity>

                    {/* Переключатель темы */}
                    <ThemeToggle size="small" />

                    {currentUser && (
                        <>
                            <TouchableOpacity
                                onPress={() => navigation.navigate('Users')}
                                style={styles.iconButton}
                            >
                                <Icon name="people" size={24} color="#fff" />
                            </TouchableOpacity>
                            
                            <TouchableOpacity
                                onPress={() => setMenuVisible(true)}
                                style={styles.iconButton}
                            >
                                <Icon name="account-circle" size={24} color="#fff" />
                            </TouchableOpacity>
                        </>
                    )}
                </View>
            </View>

            {/* Меню профиля */}
            <Modal
                visible={menuVisible}
                transparent
                animationType="fade"
                onRequestClose={() => setMenuVisible(false)}
            >
                <TouchableOpacity
                    style={[styles.modalOverlay, { backgroundColor: 'rgba(0, 0, 0, 0.5)' }]}
                    activeOpacity={1}
                    onPress={() => setMenuVisible(false)}
                >
                    <View style={[styles.menuContainer, { backgroundColor: colors.surface }]}>
                        <View style={[styles.menuHeader, { borderBottomColor: colors.divider }]}>
                            <Icon name="account-circle" size={40} color={colors.primary} />
                            <View style={styles.userInfo}>
                                <Text style={[styles.userName, { color: colors.text }]}>
                                    {currentUser?.name || 'Пользователь'}
                                </Text>
                                <Text style={[styles.userLogin, { color: colors.textSecondary }]}>
                                    @{currentUser?.login}
                                </Text>
                            </View>
                        </View>

                        <TouchableOpacity
                            style={[styles.menuItem, { borderBottomColor: colors.divider }]}
                            onPress={handleProfilePress}
                        >
                            <Icon name="person" size={20} color={colors.textSecondary} />
                            <Text style={[styles.menuItemText, { color: colors.text }]}>Профиль</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={[styles.menuItem, { borderBottomColor: colors.divider }]}
                            onPress={handleEditPress}
                        >
                            <Icon name="edit" size={20} color={colors.textSecondary} />
                            <Text style={[styles.menuItemText, { color: colors.text }]}>Редактировать</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={[styles.menuItem, { borderBottomColor: colors.divider }]}
                            onPress={handleSettingsPress}
                        >
                            <Icon name="palette" size={20} color={colors.textSecondary} />
                            <Text style={[styles.menuItemText, { color: colors.text }]}>Настройки темы</Text>
                        </TouchableOpacity>

                        <View style={[styles.menuDivider, { backgroundColor: colors.divider }]} />

                        <TouchableOpacity
                            style={[styles.menuItem, styles.logoutItem]}
                            onPress={handleLogout}
                        >
                            <Icon name="logout" size={20} color={colors.error} />
                            <Text style={[styles.menuItemText, { color: colors.error }]}>Выход</Text>
                        </TouchableOpacity>
                    </View>
                </TouchableOpacity>
            </Modal>

            {/* Настройки темы */}
            <ThemeSettings
                visible={themeSettingsVisible}
                onClose={() => setThemeSettingsVisible(false)}
            />
        </SafeAreaView>
    );
};

const styles = StyleSheet.create({
    safeArea: {
        paddingTop: Platform.OS === 'android' ? StatusBar.currentHeight : 0,
        zIndex: 1000,
    },
    header: {
        height: 56,
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        paddingHorizontal: 16,
    },
    leftContainer: {
        flexDirection: 'row',
        alignItems: 'center',
    },
    rightContainer: {
        flexDirection: 'row',
        alignItems: 'center',
    },
    title: {
        fontSize: 18,
        fontWeight: '500',
        marginLeft: 8,
    },
    iconButton: {
        padding: 8,
    },
    modalOverlay: {
        flex: 1,
        justifyContent: 'flex-start',
        alignItems: 'flex-end',
    },
    menuContainer: {
        borderRadius: 12,
        marginTop: Platform.OS === 'ios' ? 90 : 70,
        marginRight: 16,
        minWidth: 200,
        elevation: 5,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 4,
    },
    menuHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 16,
        borderBottomWidth: 1,
    },
    userInfo: {
        marginLeft: 12,
    },
    userName: {
        fontSize: 14,
        fontWeight: '600',
    },
    userLogin: {
        fontSize: 12,
        marginTop: 2,
    },
    menuItem: {
        flexDirection: 'row',
        alignItems: 'center',
        padding: 16,
        borderBottomWidth: 1,
        gap: 12,
    },
    menuItemText: {
        fontSize: 14,
    },
    menuDivider: {
        height: 1,
        marginVertical: 8,
    },
    logoutItem: {
        paddingVertical: 12,
    },
});

export default Header;
```

## 6. Создание экрана настроек темы

**src/screens/ThemeSettingsScreen.tsx**
```tsx
import React from 'react';
import {
    View,
    Text,
    StyleSheet,
    ScrollView,
    TouchableOpacity,
    Switch
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useTheme } from '../contexts/ThemeContext';
import { ThemeToggle } from '../components/ThemeToggle';

interface ThemeSettingsScreenProps {
    navigation: any;
}

const ThemeSettingsScreen: React.FC<ThemeSettingsScreenProps> = ({ navigation }) => {
    const { mode, setMode, isDark, colors } = useTheme();

    return (
        <ScrollView style={[styles.container, { backgroundColor: colors.background }]}>
            <View style={styles.content}>
                {/* Предпросмотр темы */}
                <View style={[styles.previewCard, { backgroundColor: colors.card }]}>
                    <View style={[styles.previewIcon, { backgroundColor: colors.primaryLight }]}>
                        <Icon
                            name={isDark ? 'dark-mode' : 'light-mode'}
                            size={48}
                            color={colors.primary}
                        />
                    </View>
                    <Text style={[styles.previewTitle, { color: colors.text }]}>
                        {isDark ? 'Темная тема' : 'Светлая тема'}
                    </Text>
                    <Text style={[styles.previewSubtitle, { color: colors.textSecondary }]}>
                        Текущий режим: {mode === 'system' ? 'системный' : mode === 'dark' ? 'темный' : 'светлый'}
                    </Text>
                </View>

                {/* Переключатель темы */}
                <View style={[styles.card, { backgroundColor: colors.card }]}>
                    <View style={styles.cardHeader}>
                        <Text style={[styles.cardTitle, { color: colors.text }]}>
                            Быстрое переключение
                        </Text>
                        <ThemeToggle size="medium" showLabel />
                    </View>
                </View>

                {/* Режимы темы */}
                <View style={[styles.card, { backgroundColor: colors.card }]}>
                    <Text style={[styles.cardTitle, { color: colors.text }]}>
                        Режимы темы
                    </Text>

                    <TouchableOpacity
                        style={[
                            styles.optionItem,
                            { borderBottomColor: colors.divider },
                            mode === 'system' && [styles.optionSelected, { backgroundColor: colors.primaryLight }]
                        ]}
                        onPress={() => setMode('system')}
                    >
                        <View style={styles.optionItemContent}>
                            <Icon
                                name="settings-suggest"
                                size={24}
                                color={mode === 'system' ? colors.primary : colors.textSecondary}
                            />
                            <View>
                                <Text style={[styles.optionTitle, { color: colors.text }]}>
                                    Системная
                                </Text>
                                <Text style={[styles.optionDescription, { color: colors.textSecondary }]}>
                                    Следовать системным настройкам
                                </Text>
                            </View>
                        </View>
                        {mode === 'system' && (
                            <Icon name="check" size={20} color={colors.primary} />
                        )}
                    </TouchableOpacity>

                    <TouchableOpacity
                        style={[
                            styles.optionItem,
                            { borderBottomColor: colors.divider },
                            mode === 'light' && [styles.optionSelected, { backgroundColor: colors.primaryLight }]
                        ]}
                        onPress={() => setMode('light')}
                    >
                        <View style={styles.optionItemContent}>
                            <Icon
                                name="light-mode"
                                size={24}
                                color={mode === 'light' ? colors.primary : colors.textSecondary}
                            />
                            <View>
                                <Text style={[styles.optionTitle, { color: colors.text }]}>
                                    Светлая
                                </Text>
                                <Text style={[styles.optionDescription, { color: colors.textSecondary }]}>
                                    Всегда использовать светлую тему
                                </Text>
                            </View>
                        </View>
                        {mode === 'light' && (
                            <Icon name="check" size={20} color={colors.primary} />
                        )}
                    </TouchableOpacity>

                    <TouchableOpacity
                        style={[
                            styles.optionItem,
                            mode === 'dark' && [styles.optionSelected, { backgroundColor: colors.primaryLight }]
                        ]}
                        onPress={() => setMode('dark')}
                    >
                        <View style={styles.optionItemContent}>
                            <Icon
                                name="dark-mode"
                                size={24}
                                color={mode === 'dark' ? colors.primary : colors.textSecondary}
                            />
                            <View>
                                <Text style={[styles.optionTitle, { color: colors.text }]}>
                                    Темная
                                </Text>
                                <Text style={[styles.optionDescription, { color: colors.textSecondary }]}>
                                    Всегда использовать темную тему
                                </Text>
                            </View>
                        </View>
                        {mode === 'dark' && (
                            <Icon name="check" size={20} color={colors.primary} />
                        )}
                    </TouchableOpacity>
                </View>

                {/* Цветовая схема */}
                <View style={[styles.card, { backgroundColor: colors.card }]}>
                    <Text style={[styles.cardTitle, { color: colors.text }]}>
                        Цветовая схема
                    </Text>

                    <View style={styles.colorGrid}>
                        <View style={styles.colorRow}>
                            <View style={[styles.colorItem, { backgroundColor: colors.primary }]}>
                                <Text style={styles.colorLabel}>Primary</Text>
                            </View>
                            <View style={[styles.colorItem, { backgroundColor: colors.secondary }]}>
                                <Text style={styles.colorLabel}>Secondary</Text>
                            </View>
                        </View>
                        <View style={styles.colorRow}>
                            <View style={[styles.colorItem, { backgroundColor: colors.success }]}>
                                <Text style={styles.colorLabel}>Success</Text>
                            </View>
                            <View style={[styles.colorItem, { backgroundColor: colors.warning }]}>
                                <Text style={styles.colorLabel}>Warning</Text>
                            </View>
                        </View>
                        <View style={styles.colorRow}>
                            <View style={[styles.colorItem, { backgroundColor: colors.error }]}>
                                <Text style={styles.colorLabel}>Error</Text>
                            </View>
                            <View style={[styles.colorItem, { backgroundColor: colors.info }]}>
                                <Text style={styles.colorLabel}>Info</Text>
                            </View>
                        </View>
                    </View>
                </View>

                {/* Предпросмотр компонентов */}
                <View style={[styles.card, { backgroundColor: colors.card }]}>
                    <Text style={[styles.cardTitle, { color: colors.text }]}>
                        Предпросмотр компонентов
                    </Text>

                    <View style={styles.previewContainer}>
                        <TouchableOpacity
                            style={[styles.previewButton, { backgroundColor: colors.primary }]}
                        >
                            <Text style={styles.previewButtonText}>Primary Button</Text>
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={[styles.previewButton, { backgroundColor: colors.secondary }]}
                        >
                            <Text style={styles.previewButtonText}>Secondary Button</Text>
                        </TouchableOpacity>

                        <View style={[styles.previewCard, { backgroundColor: colors.surface, borderColor: colors.border }]}>
                            <Text style={[styles.previewCardText, { color: colors.text }]}>
                                Карточка с текстом
                            </Text>
                            <Text style={[styles.previewCardSubtext, { color: colors.textSecondary }]}>
                                Вторичный текст для демонстрации
                            </Text>
                        </View>
                    </View>
                </View>
            </View>
        </ScrollView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
    },
    content: {
        padding: 16,
    },
    previewCard: {
        alignItems: 'center',
        padding: 24,
        borderRadius: 12,
        marginBottom: 16,
    },
    previewIcon: {
        width: 80,
        height: 80,
        borderRadius: 40,
        justifyContent: 'center',
        alignItems: 'center',
        marginBottom: 12,
    },
    previewTitle: {
        fontSize: 20,
        fontWeight: 'bold',
        marginBottom: 4,
    },
    previewSubtitle: {
        fontSize: 14,
    },
    card: {
        borderRadius: 12,
        padding: 16,
        marginBottom: 16,
    },
    cardHeader: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
    },
    cardTitle: {
        fontSize: 16,
        fontWeight: '600',
        marginBottom: 12,
    },
    optionItem: {
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'space-between',
        paddingVertical: 12,
        borderBottomWidth: 1,
    },
    optionItemContent: {
        flexDirection: 'row',
        alignItems: 'center',
        gap: 12,
        flex: 1,
    },
    optionTitle: {
        fontSize: 14,
        fontWeight: '500',
        marginBottom: 2,
    },
    optionDescription: {
        fontSize: 12,
    },
    optionSelected: {
        borderRadius: 8,
        marginHorizontal: -8,
        paddingHorizontal: 8,
    },
    colorGrid: {
        gap: 8,
    },
    colorRow: {
        flexDirection: 'row',
        gap: 8,
    },
    colorItem: {
        flex: 1,
        height: 60,
        borderRadius: 8,
        justifyContent: 'flex-end',
        alignItems: 'center',
        padding: 4,
    },
    colorLabel: {
        color: '#fff',
        fontSize: 10,
        fontWeight: '500',
        textShadowColor: 'rgba(0,0,0,0.5)',
        textShadowOffset: { width: 0, height: 1 },
        textShadowRadius: 2,
    },
    previewContainer: {
        gap: 12,
    },
    previewButton: {
        padding: 14,
        borderRadius: 8,
        alignItems: 'center',
    },
    previewButtonText: {
        color: '#fff',
        fontSize: 14,
        fontWeight: '600',
    },
    previewCard: {
        padding: 16,
        borderRadius: 8,
        borderWidth: 1,
    },
    previewCardText: {
        fontSize: 14,
        fontWeight: '500',
        marginBottom: 4,
    },
    previewCardSubtext: {
        fontSize: 12,
    },
});

export default ThemeSettingsScreen;
```

## 7. Обновление навигации

**src/App.tsx:**
```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'react-native';

import { AuthProvider } from './contexts/AuthContext';
import { ThemeProvider } from './contexts/ThemeContext';
import { LoadingOverlay } from './components/LoadingOverlay';
import { ErrorBoundary } from './components/ErrorBoundary';
import HomeScreen from './screens/HomeScreen';
import UsersScreen from './screens/UsersScreen';
import UsersAdvancedScreen from './screens/UsersAdvancedScreen';
import UsersServerPaginationScreen from './screens/UsersServerPaginationScreen';
import ProfileScreen from './screens/ProfileScreen';
import EditProfileScreen from './screens/EditProfileScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import LoadingDemoScreen from './screens/LoadingDemoScreen';
import ErrorDemoScreen from './screens/ErrorDemoScreen';
import ThemeSettingsScreen from './screens/ThemeSettingsScreen';
import NotFoundScreen from './screens/NotFoundScreen';
import ServerErrorScreen from './screens/ServerErrorScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    UsersAdvanced: undefined;
    UsersServerPagination: undefined;
    Profile: { userId: number };
    Edit: { userId: number };
    Auth: { registered?: boolean; returnUrl?: string } | undefined;
    Sign: undefined;
    LoadingDemo: undefined;
    ErrorDemo: undefined;
    ThemeSettings: undefined;
    NotFound: undefined;
    ServerError: { error?: string; message?: string } | undefined;
};

const Stack = createNativeStackNavigator<RootStackParamList>();

const App: React.FC = () => {
    return (
        <SafeAreaProvider>
            <StatusBar backgroundColor="#3f51b5" barStyle="light-content" />
            <ErrorBoundary>
                <ThemeProvider>
                    <AuthProvider>
                        <NavigationContainer>
                            <LoadingOverlay text="Загрузка..." showProgress />
                            <Stack.Navigator
                                screenOptions={({ navigation, route }) => ({
                                    header: () => (
                                        <Header
                                            navigation={navigation}
                                            showBack={route.name !== 'Home'}
                                            title={route.name === 'Home' ? 'Главная' : 
                                                   route.name === 'Users' ? 'Пользователи' :
                                                   route.name === 'UsersAdvanced' ? 'Расширенный' :
                                                   route.name === 'UsersServerPagination' ? 'Серверная пагинация' :
                                                   route.name === 'Profile' ? 'Профиль' :
                                                   route.name === 'Edit' ? 'Редактирование' :
                                                   route.name === 'Auth' ? 'Вход' : 
                                                   route.name === 'Sign' ? 'Регистрация' : 
                                                   route.name === 'LoadingDemo' ? 'Демо лоадера' :
                                                   route.name === 'ErrorDemo' ? 'Демо ошибок' :
                                                   route.name === 'ThemeSettings' ? 'Настройки темы' :
                                                   route.name === 'NotFound' ? '404' :
                                                   route.name === 'ServerError' ? '500' : 
                                                   'SampleApp'}
                                        />
                                    ),
                                })}
                            >
                                <Stack.Screen name="Home" component={HomeScreen} />
                                <Stack.Screen name="Users" component={UsersScreen} />
                                <Stack.Screen name="UsersAdvanced" component={UsersAdvancedScreen} />
                                <Stack.Screen name="UsersServerPagination" component={UsersServerPaginationScreen} />
                                <Stack.Screen name="Profile" component={ProfileScreen} />
                                <Stack.Screen name="Edit" component={EditProfileScreen} />
                                <Stack.Screen name="Auth" component={AuthScreen} />
                                <Stack.Screen name="Sign" component={SignScreen} />
                                <Stack.Screen name="LoadingDemo" component={LoadingDemoScreen} />
                                <Stack.Screen name="ErrorDemo" component={ErrorDemoScreen} />
                                <Stack.Screen name="ThemeSettings" component={ThemeSettingsScreen} />
                                <Stack.Screen name="NotFound" component={NotFoundScreen} />
                                <Stack.Screen name="ServerError" component={ServerErrorScreen} />
                            </Stack.Navigator>
                        </NavigationContainer>
                    </AuthProvider>
                </ThemeProvider>
            </ErrorBoundary>
        </SafeAreaProvider>
    );
};

export default App;
```

## 8. Обновление HomeScreen с ссылкой на настройки темы

**src/screens/HomeScreen.tsx:**
```tsx
// Добавить в featuresContainer:
<TouchableOpacity
    style={styles.featureItem}
    onPress={() => navigation.navigate('ThemeSettings')}
>
    <Icon name="palette" size={24} color={colors.primary} />
    <View style={styles.featureTextContainer}>
        <Text style={[styles.featureTitle, { color: colors.text }]}>Настройки темы</Text>
        <Text style={[styles.featureDescription, { color: colors.textSecondary }]}>
            Настройка внешнего вида приложения
        </Text>
    </View>
    <Icon name="chevron-right" size={24} color={colors.textSecondary} />
</TouchableOpacity>
```

## 9. Создание хука useThemedStyles

**src/hooks/useThemedStyles.ts**
```tsx
import { useMemo } from 'react';
import { StyleSheet } from 'react-native';
import { useTheme } from '../contexts/ThemeContext';

export const useThemedStyles = <T extends StyleSheet.NamedStyles<T>>(
    styleFactory: (colors: ReturnType<typeof useTheme>['colors']) => T
) => {
    const { colors } = useTheme();
    return useMemo(() => styleFactory(colors), [colors, styleFactory]);
};
```

## Тестирование функциональности

1. **Переключение темы**:
   - Нажмите на иконку темы в хедере
   - Тема должна измениться
   - Все цвета должны адаптироваться

2. **Сохранение темы**:
   - Переключите тему на темную
   - Закройте и перезапустите приложение
   - Тема должна остаться темной

3. **Системная тема**:
   - В настройках включите "Системная"
   - Тема будет меняться при изменении системных настроек

4. **Настройки темы**:
   - Перейдите на экран настроек темы
   - Попробуйте разные режимы
   - Посмотрите предпросмотр компонентов

5. **Анимации**:
   - Иконка темы анимируется при переключении
   - Плавные переходы между темами

## Сравнение Angular vs React Native подходов для смены темы

| Angular | React Native |
|---------|--------------|
| CSS классы для переключения | Контекст с цветами |
| `localStorage` | `AsyncStorage` |
| `(click)` обработчик | `onPress` |
| Динамическая смена темы | `ThemeContext` провайдер |
| Material Design темы | Кастомные цветовые схемы |
| `Renderer2` для классов | `useEffect` для обновления |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint12
git checkout -b sprint12

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint12: Смена темы приложения"

# Переключение на master
git checkout master

# Ребейз sprint12 в master
git rebase sprint12
```

Эта реализация полностью воспроизводит функциональность Angular на React Native с:
- Переключением между светлой и темной темой
- Сохранением выбранной темы в AsyncStorage
- Поддержкой системных настроек
- Плавными анимациями при переключении
- Настройками темы с предпросмотром
- Интеграцией со всеми компонентами