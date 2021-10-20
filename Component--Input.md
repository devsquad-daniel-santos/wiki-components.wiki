Component  Input

    @props(['type' => 'text', 'name', 'id' => null, 'label' => null, 'value' => null, 'wire' => null, 'containerClass' => null, 'required' => false, 'help' => null])  
      
    @php  
    $laravelName = str_replace(['[', ']'], ['.', ''], $name);  
    $id = $id ?? $name;  
    $wire = is_bool($wire) && $wire ? $laravelName : $wire;  
    $value = old($laravelName, $value);  
      
    $class = 'w-full rounded-8px shadow-sm text-sm focus:ring-xxlight border';  
    if ($attributes->get('disabled')) {  
        $class .= ' border-gray-300 bg-gray-200 text-gray-600 cursor-not-allowed';  
    } else {  
        if ($errors->has($laravelName)) {  
            $class .= ' border-red-500 focus:border-red-500';  
        } else {  
            $class .= ' border-xxlight focus:border-xxlight';  
        }  
    }  
    @endphp  
      
    <div @if ($containerClass) class="{{ $containerClass }}" @endif>  
      @if ($label)  
      <x-label :for="$id" :required="$required">{{ $label }}</x-label>  
      @endif  
      
      <input type="{{ $type }}" id="{{ $id }}" name="{{ $name }}"  
      @if ($type !== 'password') value="{{ $value }}" @endif  
     @if ($wire) wire:model="{{ $wire }}" @endif  
      {{ $attributes->merge(['class' => $class]) }}/>  
      
      @if ($help)  
      <label class="text-xs text-gray-500 mt-1" :for="$id">{{ $help }}</label>  
      @endif  
      
      <x-input.error :name="$laravelName" />  
    </div>


type => type of input ex: [passowrd, name, email...]
Name => Name of input ex: Full Name
[...]

Exemple Usage.

`<x-input :type="text" :name="full_name"` />