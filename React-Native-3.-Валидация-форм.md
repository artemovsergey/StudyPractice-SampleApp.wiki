В этом спринте мы добавим валидацию форм с использованием React Hook Form и кастомные валидаторы.

## 1. Установка дополнительных зависимостей

```bash
npm install react-hook-form
npm install @react-native-async-storage/async-storage
npm install react-native-vector-icons

# Для iOS
cd ios && pod install && cd ..
```

## 2. Создание кастомных валидаторов

**src/validators/customValidators.ts:**
```typescript
// Валидатор для проверки логина (запрет на admin)
export const validateLoginNotAdmin = (login: string): boolean => {
    return login === 'admin';
};

// Функция для создания валидатора с сообщением
export const createLoginForbiddenValidator = () => {
    return (value: string) => {
        if (value === 'admin') {
            return 'Недопустимый логин пользователя!';
        }
        return undefined;
    };
};

// Валидатор для проверки длины пароля
export const validatePasswordLength = (value: string): string | undefined => {
    if (!value) {
        return 'Пароль обязателен';
    }
    if (value.length > 8) {
        return 'Максимум 8 символов';
    }
    if (value.length < 3) {
        return 'Минимум 3 символа';
    }
    if (value === '123') {
        return 'Слишком простой пароль';
    }
    return undefined;
};

// Валидатор для проверки логина
export const validateLogin = (value: string): string | undefined => {
    if (!value) {
        return 'Логин обязателен';
    }
    if (value.length < 3) {
        return 'Логин должен содержать минимум 3 символа';
    }
    if (value === 'admin') {
        return 'Недопустимый логин пользователя!';
    }
    return undefined;
};

// Валидатор для проверки имени
export const validateName = (value: string): string | undefined => {
    if (value && value.length < 2) {
        return 'Имя должно содержать минимум 2 символа';
    }
    return undefined;
};
```

## 3. Создание компонента FormInput для переиспользования

**src/components/FormInput.tsx:**
```tsx
import React, { useState } from 'react';
import {
    View,
    Text,
    TextInput,
    StyleSheet,
    Animated,
    TouchableOpacity
} from 'react-native';
import Icon from 'react-native-vector-icons/MaterialIcons';

interface FormInputProps {
    label: string;
    value: string;
    onChangeText: (text: string) => void;
    onBlur?: () => void;
    error?: string;
    touched?: boolean;
    secureTextEntry?: boolean;
    autoCapitalize?: 'none' | 'sentences' | 'words' | 'characters';
    keyboardType?: 'default' | 'email-address' | 'numeric' | 'phone-pad';
    editable?: boolean;
    required?: boolean;
    icon?: string;
}

export const FormInput: React.FC<FormInputProps> = ({
    label,
    value,
    onChangeText,
    onBlur,
    error,
    touched,
    secureTextEntry = false,
    autoCapitalize = 'none',
    keyboardType = 'default',
    editable = true,
    required = false,
    icon
}) => {
    const [isFocused, setIsFocused] = useState(false);
    const [showPassword, setShowPassword] = useState(false);
    const animatedValue = React.useRef(new Animated.Value(value ? 1 : 0)).current;

    const handleFocus = () => {
        setIsFocused(true);
        Animated.timing(animatedValue, {
            toValue: 1,
            duration: 200,
            useNativeDriver: false,
        }).start();
    };

    const handleBlur = () => {
        setIsFocused(false);
        if (!value) {
            Animated.timing(animatedValue, {
                toValue: 0,
                duration: 200,
                useNativeDriver: false,
            }).start();
        }
        onBlur?.();
    };

    const labelStyle = {
        top: animatedValue.interpolate({
            inputRange: [0, 1],
            outputRange: [14, -10],
        }),
        fontSize: animatedValue.interpolate({
            inputRange: [0, 1],
            outputRange: [16, 12],
        }),
        color: animatedValue.interpolate({
            inputRange: [0, 1],
            outputRange: ['#999', error && touched ? '#f44336' : '#3f51b5'],
        }),
    };

    const borderColor = error && touched ? '#f44336' : isFocused ? '#3f51b5' : '#ddd';

    return (
        <View style={styles.container}>
            <Animated.Text style={[styles.label, labelStyle]}>
                {label}{required && ' *'}
            </Animated.Text>
            
            <View style={[styles.inputContainer, { borderColor }]}>
                {icon && (
                    <Icon 
                        name={icon} 
                        size={20} 
                        color={error && touched ? '#f44336' : isFocused ? '#3f51b5' : '#999'} 
                        style={styles.icon} 
                    />
                )}
                
                <TextInput
                    style={[styles.input, !editable && styles.inputDisabled]}
                    value={value}
                    onChangeText={onChangeText}
                    onFocus={handleFocus}
                    onBlur={handleBlur}
                    secureTextEntry={secureTextEntry && !showPassword}
                    autoCapitalize={autoCapitalize}
                    keyboardType={keyboardType}
                    editable={editable}
                    placeholderTextColor="#999"
                />
                
                {secureTextEntry && (
                    <TouchableOpacity
                        onPress={() => setShowPassword(!showPassword)}
                        style={styles.eyeIcon}
                    >
                        <Icon
                            name={showPassword ? 'visibility' : 'visibility-off'}
                            size={20}
                            color="#999"
                        />
                    </TouchableOpacity>
                )}
            </View>
            
            {error && touched && (
                <View style={styles.errorContainer}>
                    <Icon name="error" size={14} color="#f44336" />
                    <Text style={styles.errorText}>{error}</Text>
                </View>
            )}
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        marginBottom: 20,
        position: 'relative',
    },
    label: {
        position: 'absolute',
        left: 12,
        backgroundColor: '#fff',
        paddingHorizontal: 4,
        zIndex: 1,
    },
    inputContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        borderWidth: 1,
        borderRadius: 8,
        backgroundColor: '#fff',
        height: 48,
    },
    icon: {
        paddingLeft: 12,
    },
    input: {
        flex: 1,
        height: 48,
        paddingHorizontal: 12,
        fontSize: 16,
        color: '#333',
    },
    inputDisabled: {
        backgroundColor: '#f5f5f5',
        color: '#999',
    },
    eyeIcon: {
        paddingHorizontal: 12,
    },
    errorContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        marginTop: 4,
        marginLeft: 12,
    },
    errorText: {
        color: '#f44336',
        fontSize: 12,
        marginLeft: 4,
    },
});
```

## 4. Создание компонента FormDebug для отладки

**src/components/FormDebug.tsx:**
```tsx
import React from 'react';
import { View, Text, StyleSheet, ScrollView } from 'react-native';

interface FormDebugProps {
    formState: any;
    errors: any;
    isValid: boolean;
    isDirty: boolean;
    touched: any;
}

export const FormDebug: React.FC<FormDebugProps> = ({
    formState,
    errors,
    isValid,
    isDirty,
    touched
}) => {
    return (
        <ScrollView style={styles.container}>
            <Text style={styles.title}>Отладочная информация</Text>
            
            <View style={styles.section}>
                <Text style={styles.sectionTitle}>Статус формы:</Text>
                <Text>Valid: {isValid ? '✅' : '❌'}</Text>
                <Text>Dirty: {isDirty ? '✅' : '❌'}</Text>
            </View>

            <View style={styles.section}>
                <Text style={styles.sectionTitle}>Значения:</Text>
                {Object.entries(formState).map(([key, value]) => (
                    <Text key={key} style={styles.valueText}>
                        {key}: {JSON.stringify(value)}
                    </Text>
                ))}
            </View>

            <View style={styles.section}>
                <Text style={styles.sectionTitle}>Ошибки:</Text>
                {Object.keys(errors).length === 0 ? (
                    <Text>Нет ошибок</Text>
                ) : (
                    Object.entries(errors).map(([key, value]: [string, any]) => (
                        <Text key={key} style={styles.errorText}>
                            {key}: {value.message}
                        </Text>
                    ))
                )}
            </View>

            <View style={styles.section}>
                <Text style={styles.sectionTitle}>Touched поля:</Text>
                {Object.keys(touched).length === 0 ? (
                    <Text>Нет touched полей</Text>
                ) : (
                    Object.entries(touched).map(([key, value]: [string, any]) => (
                        <Text key={key}>
                            {key}: {value ? '✅' : '❌'}
                        </Text>
                    ))
                )}
            </View>
        </ScrollView>
    );
};

const styles = StyleSheet.create({
    container: {
        backgroundColor: '#f5f5f5',
        padding: 16,
        borderRadius: 8,
        marginTop: 16,
        maxHeight: 300,
    },
    title: {
        fontSize: 16,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 12,
    },
    section: {
        marginBottom: 12,
    },
    sectionTitle: {
        fontSize: 14,
        fontWeight: '600',
        color: '#666',
        marginBottom: 4,
    },
    valueText: {
        fontSize: 12,
        color: '#333',
        marginLeft: 8,
    },
    errorText: {
        fontSize: 12,
        color: '#f44336',
        marginLeft: 8,
    },
});
```

## 5. Обновление экрана регистрации с валидацией

**src/screens/SignScreen.tsx:**
```tsx
import React, { useState, useEffect } from 'react';
import {
    View,
    Text,
    StyleSheet,
    KeyboardAvoidingView,
    Platform,
    ScrollView,
    TouchableOpacity,
    ActivityIndicator,
    Alert
} from 'react-native';
import { useForm, Controller } from 'react-hook-form';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';
import { FormInput } from '../components/FormInput';
import { FormDebug } from '../components/FormDebug';
import { validateLogin, validatePasswordLength, validateName } from '../validators/customValidators';

interface SignFormData {
    login: string;
    password: string;
    name: string;
}

interface SignScreenProps {
    navigation: any;
}

const SignScreen: React.FC<SignScreenProps> = ({ navigation }) => {
    const [loading, setLoading] = useState(false);
    const [serverError, setServerError] = useState<string | null>(null);
    const [showDebug, setShowDebug] = useState(__DEV__); // Только в разработке
    const { register: registerUser } = useAuth();

    const {
        control,
        handleSubmit,
        watch,
        formState: { errors, isValid, isDirty, touchedFields },
        setError,
        clearErrors
    } = useForm<SignFormData>({
        mode: 'onChange',
        defaultValues: {
            login: '',
            password: '',
            name: ''
        }
    });

    const loginValue = watch('login');
    const passwordValue = watch('password');

    // Очистка ошибки для логина при изменении
    useEffect(() => {
        if (loginValue !== 'admin') {
            clearErrors('login');
        }
    }, [loginValue, clearErrors]);

    const onSubmit = async (data: SignFormData) => {
        try {
            setLoading(true);
            setServerError(null);
            await registerUser(data);
            navigation.replace('Auth');
        } catch (err: any) {
            const errors = err.response?.data?.errors;
            if (errors) {
                if (errors.Login) {
                    setError('login', { 
                        type: 'manual', 
                        message: errors.Login[0] 
                    });
                }
                if (errors.Password) {
                    setError('password', { 
                        type: 'manual', 
                        message: errors.Password[0] 
                    });
                }
                setServerError('Проверьте правильность заполнения полей');
            } else {
                setServerError(err.response?.data?.message || 'Ошибка регистрации');
            }
        } finally {
            setLoading(false);
        }
    };

    return (
        <KeyboardAvoidingView
            style={styles.container}
            behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        >
            <ScrollView
                contentContainerStyle={styles.scrollContent}
                keyboardShouldPersistTaps="handled"
            >
                <View style={styles.content}>
                    <View style={styles.header}>
                        <Icon name="person-add" size={60} color="#3f51b5" />
                        <Text style={styles.title}>Регистрация</Text>
                        <Text style={styles.subtitle}>Создайте новый аккаунт</Text>
                    </View>

                    <View style={styles.form}>
                        {serverError && (
                            <View style={styles.serverErrorContainer}>
                                <Icon name="error" size={16} color="#f44336" />
                                <Text style={styles.serverErrorText}>{serverError}</Text>
                            </View>
                        )}

                        {/* Поле Name */}
                        <Controller
                            control={control}
                            name="name"
                            rules={{ validate: validateName }}
                            render={({ field: { onChange, onBlur, value } }) => (
                                <FormInput
                                    label="Имя"
                                    value={value}
                                    onChangeText={onChange}
                                    onBlur={onBlur}
                                    error={errors.name?.message}
                                    touched={touchedFields.name}
                                    autoCapitalize="words"
                                    icon="badge"
                                />
                            )}
                        />

                        {/* Поле Login */}
                        <Controller
                            control={control}
                            name="login"
                            rules={{ validate: validateLogin }}
                            render={({ field: { onChange, onBlur, value } }) => (
                                <FormInput
                                    label="Логин"
                                    value={value}
                                    onChangeText={onChange}
                                    onBlur={onBlur}
                                    error={errors.login?.message}
                                    touched={touchedFields.login}
                                    required
                                    icon="person"
                                />
                            )}
                        />

                        {/* Дополнительное предупреждение для admin */}
                        {loginValue === 'admin' && touchedFields.login && !errors.login && (
                            <View style={styles.warningContainer}>
                                <Icon name="warning" size={16} color="#ff9800" />
                                <Text style={styles.warningText}>
                                    Недопустимый логин пользователя!
                                </Text>
                            </View>
                        )}

                        {/* Поле Password */}
                        <Controller
                            control={control}
                            name="password"
                            rules={{ validate: validatePasswordLength }}
                            render={({ field: { onChange, onBlur, value } }) => (
                                <FormInput
                                    label="Пароль"
                                    value={value}
                                    onChangeText={onChange}
                                    onBlur={onBlur}
                                    error={errors.password?.message}
                                    touched={touchedFields.password}
                                    secureTextEntry
                                    required
                                    icon="lock"
                                />
                            )}
                        />

                        {/* Индикатор сложности пароля */}
                        {passwordValue && passwordValue.length > 0 && (
                            <View style={styles.passwordStrength}>
                                <Text style={styles.strengthLabel}>Сложность пароля:</Text>
                                <View style={styles.strengthBar}>
                                    <View style={[
                                        styles.strengthIndicator,
                                        {
                                            width: `${Math.min(passwordValue.length * 12.5, 100)}%`,
                                            backgroundColor: passwordValue.length < 4 ? '#f44336' :
                                                           passwordValue.length < 6 ? '#ff9800' : '#4caf50'
                                        }
                                    ]} />
                                </View>
                            </View>
                        )}

                        {/* Индикатор несохраненных изменений */}
                        {isDirty && (
                            <View style={styles.dirtyIndicator}>
                                <Icon name="info" size={16} color="#2196f3" />
                                <Text style={styles.dirtyText}>
                                    ✏️ У вас есть несохраненные изменения
                                </Text>
                            </View>
                        )}

                        <TouchableOpacity
                            style={[styles.button, (!isValid || loading) && styles.buttonDisabled]}
                            onPress={handleSubmit(onSubmit)}
                            disabled={!isValid || loading}
                        >
                            {loading ? (
                                <ActivityIndicator color="#fff" />
                            ) : (
                                <Text style={styles.buttonText}>Зарегистрироваться</Text>
                            )}
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={styles.linkButton}
                            onPress={() => navigation.navigate('Auth')}
                        >
                            <Text style={styles.linkText}>
                                Уже есть аккаунт? Войти
                            </Text>
                        </TouchableOpacity>

                        {/* Отладочная информация (только для разработки) */}
                        {showDebug && (
                            <Controller
                                control={control}
                                render={({ fieldState }) => (
                                    <FormDebug
                                        formState={watch()}
                                        errors={errors}
                                        isValid={isValid}
                                        isDirty={isDirty}
                                        touched={touchedFields}
                                    />
                                )}
                                name="debug"
                            />
                        )}

                        {/* Кнопка для скрытия/показа отладки */}
                        {__DEV__ && (
                            <TouchableOpacity
                                style={styles.debugButton}
                                onPress={() => setShowDebug(!showDebug)}
                            >
                                <Text style={styles.debugButtonText}>
                                    {showDebug ? 'Скрыть отладку' : 'Показать отладку'}
                                </Text>
                            </TouchableOpacity>
                        )}
                    </View>
                </View>
            </ScrollView>
        </KeyboardAvoidingView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    scrollContent: {
        flexGrow: 1,
    },
    content: {
        flex: 1,
        padding: 20,
    },
    header: {
        alignItems: 'center',
        marginBottom: 30,
    },
    title: {
        fontSize: 32,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 16,
        marginBottom: 8,
    },
    subtitle: {
        fontSize: 16,
        color: '#666',
    },
    form: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 20,
        elevation: 4,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    serverErrorContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#ffebee',
        padding: 12,
        borderRadius: 8,
        marginBottom: 16,
    },
    serverErrorText: {
        color: '#f44336',
        fontSize: 14,
        marginLeft: 8,
        flex: 1,
    },
    warningContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#fff3e0',
        padding: 10,
        borderRadius: 8,
        marginBottom: 16,
    },
    warningText: {
        color: '#ff9800',
        fontSize: 12,
        marginLeft: 8,
        flex: 1,
    },
    passwordStrength: {
        marginBottom: 16,
    },
    strengthLabel: {
        fontSize: 12,
        color: '#666',
        marginBottom: 4,
    },
    strengthBar: {
        height: 4,
        backgroundColor: '#e0e0e0',
        borderRadius: 2,
        overflow: 'hidden',
    },
    strengthIndicator: {
        height: '100%',
        borderRadius: 2,
    },
    dirtyIndicator: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e3f2fd',
        padding: 10,
        borderRadius: 8,
        marginBottom: 16,
    },
    dirtyText: {
        color: '#2196f3',
        fontSize: 12,
        marginLeft: 8,
    },
    button: {
        backgroundColor: '#3f51b5',
        borderRadius: 8,
        height: 48,
        justifyContent: 'center',
        alignItems: 'center',
        marginTop: 8,
    },
    buttonDisabled: {
        backgroundColor: '#9fa8da',
    },
    buttonText: {
        color: '#fff',
        fontSize: 16,
        fontWeight: '600',
    },
    linkButton: {
        marginTop: 16,
        alignItems: 'center',
    },
    linkText: {
        color: '#3f51b5',
        fontSize: 14,
    },
    debugButton: {
        marginTop: 20,
        padding: 10,
        backgroundColor: '#f0f0f0',
        borderRadius: 8,
        alignItems: 'center',
    },
    debugButtonText: {
        color: '#666',
        fontSize: 12,
    },
});

export default SignScreen;
```

## 6. Обновление экрана авторизации с валидацией

**src/screens/AuthScreen.tsx:**
```tsx
import React, { useState, useEffect } from 'react';
import {
    View,
    Text,
    StyleSheet,
    KeyboardAvoidingView,
    Platform,
    ScrollView,
    TouchableOpacity,
    ActivityIndicator,
    Alert
} from 'react-native';
import { useForm, Controller } from 'react-hook-form';
import Icon from 'react-native-vector-icons/MaterialIcons';
import { useAuth } from '../contexts/AuthContext';
import { FormInput } from '../components/FormInput';

interface AuthFormData {
    login: string;
    password: string;
}

interface AuthScreenProps {
    navigation: any;
    route: any;
}

const AuthScreen: React.FC<AuthScreenProps> = ({ navigation, route }) => {
    const [loading, setLoading] = useState(false);
    const [successMessage, setSuccessMessage] = useState<string | null>(null);
    const { login } = useAuth();

    useEffect(() => {
        if (route.params?.registered) {
            setSuccessMessage('Регистрация успешна! Теперь вы можете войти.');
        }
    }, [route.params]);

    const {
        control,
        handleSubmit,
        formState: { errors, isValid, touchedFields }
    } = useForm<AuthFormData>({
        mode: 'onChange',
        defaultValues: {
            login: '',
            password: ''
        }
    });

    const validateLogin = (value: string) => {
        if (!value) return 'Логин обязателен';
        return undefined;
    };

    const validatePassword = (value: string) => {
        if (!value) return 'Пароль обязателен';
        if (value.length < 3) return 'Пароль должен содержать минимум 3 символа';
        return undefined;
    };

    const onSubmit = async (data: AuthFormData) => {
        try {
            setLoading(true);
            await login(data.login, data.password);
            navigation.replace('Home');
        } catch (error) {
            // Ошибка уже обработана в контексте
        } finally {
            setLoading(false);
        }
    };

    return (
        <KeyboardAvoidingView
            style={styles.container}
            behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        >
            <ScrollView
                contentContainerStyle={styles.scrollContent}
                keyboardShouldPersistTaps="handled"
            >
                <View style={styles.content}>
                    <View style={styles.header}>
                        <Icon name="lock" size={60} color="#3f51b5" />
                        <Text style={styles.title}>Авторизация</Text>
                        <Text style={styles.subtitle}>Войдите в свой аккаунт</Text>
                    </View>

                    <View style={styles.form}>
                        {successMessage && (
                            <View style={styles.successContainer}>
                                <Icon name="check-circle" size={16} color="#4caf50" />
                                <Text style={styles.successText}>{successMessage}</Text>
                            </View>
                        )}

                        {/* Поле Login */}
                        <Controller
                            control={control}
                            name="login"
                            rules={{ validate: validateLogin }}
                            render={({ field: { onChange, onBlur, value } }) => (
                                <FormInput
                                    label="Логин"
                                    value={value}
                                    onChangeText={onChange}
                                    onBlur={onBlur}
                                    error={errors.login?.message}
                                    touched={touchedFields.login}
                                    required
                                    icon="person"
                                />
                            )}
                        />

                        {/* Поле Password */}
                        <Controller
                            control={control}
                            name="password"
                            rules={{ validate: validatePassword }}
                            render={({ field: { onChange, onBlur, value } }) => (
                                <FormInput
                                    label="Пароль"
                                    value={value}
                                    onChangeText={onChange}
                                    onBlur={onBlur}
                                    error={errors.password?.message}
                                    touched={touchedFields.password}
                                    secureTextEntry
                                    required
                                    icon="lock"
                                />
                            )}
                        />

                        <TouchableOpacity
                            style={[styles.button, (!isValid || loading) && styles.buttonDisabled]}
                            onPress={handleSubmit(onSubmit)}
                            disabled={!isValid || loading}
                        >
                            {loading ? (
                                <ActivityIndicator color="#fff" />
                            ) : (
                                <Text style={styles.buttonText}>Войти</Text>
                            )}
                        </TouchableOpacity>

                        <TouchableOpacity
                            style={styles.linkButton}
                            onPress={() => navigation.navigate('Sign')}
                        >
                            <Text style={styles.linkText}>
                                Нет аккаунта? Зарегистрироваться
                            </Text>
                        </TouchableOpacity>
                    </View>
                </View>
            </ScrollView>
        </KeyboardAvoidingView>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
    },
    scrollContent: {
        flexGrow: 1,
    },
    content: {
        flex: 1,
        justifyContent: 'center',
        padding: 20,
    },
    header: {
        alignItems: 'center',
        marginBottom: 40,
    },
    title: {
        fontSize: 32,
        fontWeight: 'bold',
        color: '#333',
        marginTop: 16,
        marginBottom: 8,
    },
    subtitle: {
        fontSize: 16,
        color: '#666',
    },
    form: {
        backgroundColor: '#fff',
        borderRadius: 12,
        padding: 20,
        elevation: 4,
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
    },
    successContainer: {
        flexDirection: 'row',
        alignItems: 'center',
        backgroundColor: '#e8f5e8',
        padding: 12,
        borderRadius: 8,
        marginBottom: 16,
    },
    successText: {
        color: '#4caf50',
        fontSize: 14,
        marginLeft: 8,
        flex: 1,
    },
    button: {
        backgroundColor: '#3f51b5',
        borderRadius: 8,
        height: 48,
        justifyContent: 'center',
        alignItems: 'center',
        marginTop: 8,
    },
    buttonDisabled: {
        backgroundColor: '#9fa8da',
    },
    buttonText: {
        color: '#fff',
        fontSize: 16,
        fontWeight: '600',
    },
    linkButton: {
        marginTop: 16,
        alignItems: 'center',
    },
    linkText: {
        color: '#3f51b5',
        fontSize: 14,
    },
});

export default AuthScreen;
```

## 7. Создание асинхронного валидатора (задание со звездочкой)

**src/services/validation.service.ts:**
```typescript
import api from './api.config';

class ValidationService {
    async checkLoginUnique(login: string): Promise<boolean> {
        try {
            const response = await api.get(`/Users/check-login?login=${login}`);
            return response.data.isUnique;
        } catch (error) {
            console.error('Error checking login uniqueness:', error);
            return false;
        }
    }
}

export const validationService = new ValidationService();
```

## 8. Обновление навигации для передачи параметров

**src/App.tsx:**
```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'react-native';

import { AuthProvider } from './contexts/AuthContext';
import HomeScreen from './screens/HomeScreen';
import UsersScreen from './screens/UsersScreen';
import AuthScreen from './screens/AuthScreen';
import SignScreen from './screens/SignScreen';
import Header from './components/Header';

export type RootStackParamList = {
    Home: undefined;
    Users: undefined;
    Auth: { registered?: boolean } | undefined;
    Sign: undefined;
};

const Stack = createNativeStackNavigator<RootStackParamList>();

const App: React.FC = () => {
    return (
        <SafeAreaProvider>
            <StatusBar backgroundColor="#3f51b5" barStyle="light-content" />
            <AuthProvider>
                <NavigationContainer>
                    <Stack.Navigator
                        screenOptions={({ navigation, route }) => ({
                            header: () => (
                                <Header
                                    navigation={navigation}
                                    showBack={route.name !== 'Home'}
                                    title={route.name === 'Home' ? 'Главная' : 
                                           route.name === 'Users' ? 'Пользователи' :
                                           route.name === 'Auth' ? 'Вход' : 'Регистрация'}
                                />
                            ),
                        })}
                    >
                        <Stack.Screen name="Home" component={HomeScreen} />
                        <Stack.Screen name="Users" component={UsersScreen} />
                        <Stack.Screen name="Auth" component={AuthScreen} />
                        <Stack.Screen name="Sign" component={SignScreen} />
                    </Stack.Navigator>
                </NavigationContainer>
            </AuthProvider>
        </SafeAreaProvider>
    );
};

export default App;
```

## Тестирование функциональности

1. **Валидация полей**:
   - Оставьте поля пустыми - появятся сообщения об ошибках
   - Введите "admin" в поле логина - появится предупреждение
   - Введите пароль длиннее 8 символов - появится ошибка

2. **Индикаторы**:
   - При изменении полей появляется индикатор несохраненных изменений
   - Отображается сложность пароля
   - Визуальная обратная связь при фокусе на полях

3. **Сообщения об успехе**:
   - После успешной регистрации показывается сообщение на экране входа

4. **Отладка** (только для разработки):
   - Отображается панель с отладочной информацией
   - Можно скрыть/показать отладку

## Сравнение Angular vs React Native подходов для валидации

| Angular | React Native |
|---------|--------------|
| `FormGroup`, `FormControl` | `react-hook-form` с `useForm` |
| `Validators` класс | Кастомные функции валидации |
| `(ngModel)` двустороннее связывание | `Controller` + `onChangeText` |
| `*ngIf` для ошибок | Условный рендеринг |
| CSS классы для стилей | StyleSheet API |
| Асинхронные валидаторы | Асинхронные функции + `setError` |

## Команды Git

```bash
# Проверка статуса
git status

# Создание ветки sprint3
git checkout -b sprint3

# Добавление всех изменений
git add -A

# Создание коммита
git commit -m "Выполнен sprint3: Валидация форм"

# Переключение на master
git checkout master

# Ребейз sprint3 в master
git rebase sprint3
```

Эта реализация полностью воспроизводит функциональность Angular на React Native с:
- Валидацией всех полей формы
- Кастомными валидаторами (запрет на логин "admin")
- Визуальной обратной связью для пользователя
- Индикатором сложности пароля
- Отладочной информацией для разработки